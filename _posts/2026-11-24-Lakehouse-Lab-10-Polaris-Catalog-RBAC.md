---
title: "[로컬 레이크하우스 #10] Polaris 카탈로그와 권한 4단계 — spark는 쓰고 trino는 읽게 만들기 (principal → principal role → catalog role → privilege)"
date: 2026-11-24 01:00:00 +0900
categories: [Data-Engineering, Lakehouse]
tags: [apache-polaris, apache-iceberg, rbac, oauth2, jwt, data-governance, credential-vending, seaweedfs, rest-api]
mermaid: true
render_with_liquid: false
---

## 📚 들어가며

[9편](/posts/Lakehouse-Lab-09-Polaris-Server-Bootstrap/)에서 Polaris 서버를 띄우고 부트스트랩으로 **root 계정**을 만들었다. 이번 편은 그 root 계정으로 Polaris 관리 API를 호출해 실제로 쓸 것들을 만든다. Lab 5의 후반부다.

- **카탈로그** `lakehouse` 하나 ([5편](/posts/Lakehouse-Lab-05-SeaweedFS-S3-Storage/)에서 만든 `lakehouse` 버킷 위)
- **역할 4개**: principal role `engineer`·`analyst`, catalog role `lakehouse_writer`·`lakehouse_reader`
- **서비스 계정 2개**: `spark`(쓰기), `trino`(읽기). 발급된 자격 증명은 각 엔진 네임스페이스의 Kubernetes Secret으로 넘긴다

이 작업은 모두 `scripts/polaris-setup.sh` 한 번으로 끝난다. 이번 편에서 이해하려는 것은 세 가지다.

- **권한은 4단계로 잇는다** — 계정(principal)에 권한을 직접 주지 않는다. "계정 → 직무 역할(principal role) → 카탈로그별 역할(catalog role) → 실제 권한(privilege)" 순서로 연결한다.
- **credential vending을 껐다** — SeaweedFS에는 STS가 없어서 `stsUnavailable: true`로 껐다. 그래서 Spark·Trino가 각자 S3 키를 들고 간다. 그 결과 이 구성에서는 **Polaris 권한이 메타데이터 접근만** 막는다.
- **여러 번 실행해도 안전한 스크립트** — 409(이미 있음)를 성공으로 본다. principal은 재실행할 때 자격 증명을 rotate한다. clientSecret이 생성 응답에서 **딱 한 번만** 나오기 때문이다.

| | 가이드 | 내 practice |
|---|---|---|
| port-forward | `svc/polaris 8181:8181 8182:8182` | 스크립트 실행엔 `svc/polaris 8181:8181`만, health 확인엔 `deploy/polaris 8181:8181 8182:8182`. **가이드 명령은 오타라 실패한다**(6장) |
| 스크립트 | `scripts/polaris-setup.sh` | 같음 |

> **이번 편 학습 지도**
>
> ```
> 권한 모델 (1장)              저장소 설정 (2장)           스크립트 (3장)               확인 (4~5장)              삽질 (6장)
> ───────────────              ─────────────────           ──────────────               ────────────              ──────────
> 🔦 RBAC 4단계                 카탈로그 storageConfigInfo   mgmt(): stdout/stderr 분리   API로 4단계 전부 조회      가이드 port-forward 오타
> 왜 계정에 직접 안 주나         🔦 credential vending 끔     409 = 성공 🔦                 /config의 prefix          Service 2개, 포트 따로
> OAuth2 client_credentials    path-style · allowedLocations  principal은 rotate          entities type_code        port-forward는 Pod로 간다
> ```

---

## 1. Polaris의 권한 모델 — RBAC 4단계

### 1-1. 🔦 계정 → 직무 → 카탈로그 역할 → 권한

가이드 27쪽의 권한 표다.

| principal (누가) | principal role (직무) | catalog role (카탈로그 `lakehouse` 안의 역할) | privilege (무엇을) |
|---|---|---|---|
| `spark` | `engineer` | `lakehouse_writer` | `CATALOG_MANAGE_CONTENT` |
| `trino` | `analyst` | `lakehouse_reader` | `NAMESPACE_LIST`, `NAMESPACE_READ_PROPERTIES`, `TABLE_LIST`, `TABLE_READ_PROPERTIES`, `TABLE_READ_DATA` |

```mermaid
flowchart LR
    subgraph P["principal<br>(누가)"]
      SP["spark"]
      TR["trino"]
    end
    subgraph PR["principal role<br>(직무 · 카탈로그 무관)"]
      EN["engineer"]
      AN["analyst"]
    end
    subgraph CR["catalog role<br>(lakehouse 안에서만)"]
      W["lakehouse_writer"]
      R["lakehouse_reader"]
    end
    subgraph PV["privilege<br>(무엇을)"]
      MC["CATALOG_MANAGE_CONTENT"]
      RD["읽기 권한 5개"]
    end

    SP --> EN --> W --> MC
    TR --> AN --> R --> RD

    style PR fill:#1a3a4a,color:#fff
    style CR fill:#3a2a4a,color:#fff
    style MC fill:#00875A,color:#fff
    style RD fill:#5A45FF,color:#fff
```

| 단계 | 뜻 |
|---|---|
| **principal** | 사람이나 서비스 계정. OAuth2 `client_id`/`client_secret`을 가진다 |
| **principal role** | 계정에 붙는 **직무 단위** 역할. **카탈로그와 무관**하다 |
| **catalog role** | **특정 카탈로그 안에서만** 의미가 있는 역할. 실제 privilege는 여기에 붙는다 |
| **privilege** | 카탈로그·네임스페이스·테이블에 대해 할 수 있는 동작 |

`CATALOG_MANAGE_CONTENT`는 카탈로그 **안의** 네임스페이스·테이블을 만들고, 고치고, 지우는 권한이다. **카탈로그 자체의 설정이나 권한 관리는 포함하지 않는다.** spark는 테이블을 마음대로 만들 수 있지만, 다른 계정에 권한을 줄 수는 없다.

### 1-2. 왜 4단계로 나누나

계정에 권한을 바로 붙이면 단계가 하나로 끝난다. 그런데 카탈로그와 사람이 늘어나는 상황을 생각해 보면 차이가 난다.

```mermaid
flowchart TB
    subgraph DIRECT["❌ 계정에 직접 붙이면"]
      direction LR
      U1["analyst A"] --> G1["A 카탈로그 읽기 5개<br>B 카탈로그 읽기 5개"]
      U2["analyst B"] --> G2["A 카탈로그 읽기 5개<br>B 카탈로그 읽기 5개"]
      U3["analyst C"] --> G3["… 사람마다 반복"]
    end
    subgraph LAYER["✅ 4단계로 나누면"]
      direction LR
      V1["analyst A"] --> ROLE["principal role<br>analyst"]
      V2["analyst B"] --> ROLE
      V3["analyst C"] --> ROLE
      ROLE --> CA["A 카탈로그<br>reader"]
      ROLE --> CB["B 카탈로그<br>reader"]
    end

    style DIRECT fill:#4a1a1a,color:#fff
    style LAYER fill:#0a3a1a,color:#fff
```

- **사람이 늘면** 계정에 principal role 하나만 붙이면 된다.
- **카탈로그가 늘면**(예: 부서별) principal role에 그 카탈로그의 catalog role을 하나 더 붙이면 된다. "analyst 직무는 A 카탈로그 reader, B 카탈로그 reader" 식으로 조합한다.
- privilege는 catalog role에서만 관리한다. 계정마다 privilege를 일일이 붙이지 않는다.

**역할 이름을 서비스 이름(spark/trino)이 아니라 직무(engineer/analyst)로 지은 것**도 같은 이유다. 나중에 사람 계정이나 다른 엔진(예: Flink)이 생겨도 기존 role에 붙이기만 하면 된다.

### 1-3. OAuth2 client_credentials와 토큰

엔진과 스크립트는 모두 같은 방법으로 Polaris에 로그인한다.

```mermaid
sequenceDiagram
    participant C as 엔진 / 스크립트
    participant P as Polaris (8181)
    C->>P: POST /api/catalog/v1/oauth/tokens<br>grant_type=client_credentials<br>client_id · client_secret<br>scope=PRINCIPAL_ROLE:ALL
    P-->>C: access_token (JWT, 1시간)
    C->>P: GET /api/...<br>Authorization: Bearer 토큰
    P-->>C: 응답 (토큰의 principal role 기준으로 권한 판단)
```

- `client_credentials`는 사람이 로그인 화면을 거치지 않고 **프로그램이 자기 자격 증명으로** 토큰을 받는 OAuth2 방식이다.
- `scope=PRINCIPAL_ROLE:ALL`은 "이 계정에 붙은 principal role **전부**를 이 토큰에서 활성화한다"는 뜻이다.

토큰의 payload를 디코드해 보면 이렇다(서명과 토큰 원문, 식별자 claim은 뺐다).

```
header: {"alg":"HS256","typ":"JWT"}         ← 9편의 symmetric key로 서명
claims: {"iss":"polaris", "client_id":"root", "scope":"PRINCIPAL_ROLE:ALL",
         "iat":..., "exp":...(iat + 3600) }    ← 9편 application.properties의 PT1H와 일치
```

9편에서 본 설정이 그대로 보인다. `HS256`은 대칭 키 서명이고, 그 키가 `polaris-token-broker` Secret이다. 수명도 `PT1H`대로 1시간이다.

---

## 2. 카탈로그 저장소 설정과 credential vending

### 2-1. 카탈로그 생성 요청의 각 값

스크립트가 보내는 카탈로그 생성 요청은 이렇다.

```json
{"catalog": {
  "name": "lakehouse", "type": "INTERNAL", "readOnly": false,
  "properties": {
    "default-base-location": "s3://lakehouse/warehouse",
    "polaris.config.drop-with-purge.enabled": "true"
  },
  "storageConfigInfo": {
    "storageType": "S3",
    "allowedLocations": ["s3://lakehouse/warehouse"],
    "endpoint": "http://seaweedfs-all-in-one.storage.svc:8333",
    "pathStyleAccess": true,
    "stsUnavailable": true,
    "region": "us-east-1"
  }
}}
```

| 값 | 의미 |
|---|---|
| `type: INTERNAL` | Polaris가 **직접 관리하는** 카탈로그. 외부 카탈로그를 연결해 읽기만 하는 `EXTERNAL`과 구분된다 |
| `default-base-location` | 새 테이블의 기본 저장 위치. 5편에서 만든 `lakehouse` 버킷 |
| `allowedLocations` | 이 카탈로그의 테이블이 놓일 수 있는 경로. **이 밖의 경로로 테이블을 만들면 거부된다** |
| `endpoint` | AWS S3 대신 SeaweedFS의 **클러스터 내부 주소**([6편 2-1](/posts/Lakehouse-Lab-06-SeaweedFS-Internal-Access-Break-Fix/)) |
| `pathStyleAccess: true` | `http://endpoint/버킷/키` 형태의 주소를 쓴다. AWS 기본값인 virtual-hosted(`버킷.endpoint`) 방식은 클러스터 내부 DNS로 풀리지 않는다([6편 5장](/posts/Lakehouse-Lab-06-SeaweedFS-Internal-Access-Break-Fix/)에서 직접 깨 봤다) |
| `stsUnavailable: true` | **credential vending을 끈다** (2-2) |
| `region` | `us-east-1` |
| `polaris.config.drop-with-purge.enabled` | `DROP TABLE ... PURGE`로 S3 데이터 파일까지 지우는 것을 허용 |

> 카탈로그의 `region`은 `us-east-1`인데, 9편에서 Polaris 서버의 env `AWS_REGION`은 `ap-northeast-2`로 적었다. 두 값이 서로 다르다. 영향이 있는지는 🤔 아직 확인하지 못했다(9편 6장).

### 2-2. 🔦 credential vending — 켰을 때와 껐을 때

Polaris는 원래 **AWS STS**로 **그 테이블 경로에만 쓸 수 있는 임시 자격 증명**을 만들어 엔진에 나눠 줄 수 있다. 이것이 **credential vending**이다.

```mermaid
flowchart TB
    subgraph ON["켰을 때 (AWS · STS 지원 스토리지)"]
      direction LR
      E1["엔진<br>장기 S3 키 없음"] -->|"① 테이블 로드<br>X-Iceberg-Access-Delegation:<br>vended-credentials"| P1["Polaris"]
      P1 -->|"② STS로 임시 키 발급<br>(이 테이블 경로만)"| STS["STS"]
      P1 -->|"③ 메타데이터 + 임시 키"| E1
      E1 -->|"④ 임시 키로 접근"| S1[("S3")]
    end
    subgraph OFF["껐을 때 (이 실습: stsUnavailable: true)"]
      direction LR
      E2["엔진<br>lakehouse-s3 Secret<br>장기 S3 키 보유"] -->|"① 테이블 로드"| P2["Polaris"]
      P2 -->|"② 메타데이터만"| E2
      E2 -->|"③ 자기 키로 직접 접근<br>(버킷 전체)"| S2[("SeaweedFS")]
    end

    style ON fill:#0a3a1a,color:#fff
    style OFF fill:#4a3a1a,color:#fff
```

| | 켰을 때 | 껐을 때 (이 실습) |
|---|---|---|
| 엔진이 가진 S3 키 | 없음. Polaris가 그때그때 임시 키를 준다 | 장기 S3 키 ([3편](/posts/Lakehouse-Lab-03-ArgoCD-Helm-Install-and-Secrets/)의 `lakehouse-s3` Secret) |
| S3 접근 범위 | **테이블 경로 단위**로 좁혀진다 | 키가 허용하는 전체 |
| Polaris 권한이 막는 것 | 메타데이터 **+ 데이터** | **메타데이터만** |

SeaweedFS에는 STS가 없으므로 이 기능을 끈다. 가이드 설명으로는, AWS나 STS를 켠 Ceph RGW·MinIO를 쓰는 고객사라면 `stsUnavailable`을 빼고, 클라이언트가 `X-Iceberg-Access-Delegation: vended-credentials` 헤더를 보내는 구성이 된다(📺 가이드 설명 기준).

### 2-3. 그래서 생기는 거버넌스의 빈틈

지금 구성에서 trino는 Polaris에서 **읽기** 권한만 있다. 하지만 trino가 가진 `lakehouse-s3` Secret의 S3 키는 SeaweedFS에서 **`Admin/Read/Write`** 권한을 가진 계정이다(3편의 identities JSON).

```
trino ──Polaris API──▶ "테이블 만들기" → 거부 (권한 없음)          ✅ 막힘
trino ──S3 직접──────▶ s3://lakehouse/warehouse/... 에 파일 쓰기   ⚠️ 기술적으로 가능
```

(🤔 둘 다 권한 구성으로 본 예상이다. 직접 시도해 보지는 않았다.)

Polaris를 거치지 않고 S3에 직접 쓰는 것은 막을 수 없다. **권한이 메타데이터 계층에서만 지켜지는 셈**이다. 운영 환경이라면 이렇게 보완할 수 있다.

- STS를 지원하는 스토리지를 쓰고 vended credentials를 켠다.
- 또는 엔진별로 S3 계정을 나누고 버킷 정책으로 막는다(예: trino 계정은 Read만).

**고객사 스토리지가 STS를 지원하는가**가 설치 설계의 체크 항목이 된다.

---

## 3. `scripts/polaris-setup.sh` 읽기

### 3-1. 전문

가이드의 정답 저장소와 같다.

```bash
#!/usr/bin/env bash
# Polaris 초기 설정: 카탈로그 + 역할 + 서비스 계정(spark, trino) + K8s Secret
# 먼저 다른 터미널에서: kubectl -n polaris port-forward svc/polaris 8181:8181
# 여러 번 실행해도 된다. (이미 있는 principal은 자격 증명을 rotate 한다)
set -euo pipefail
# shellcheck disable=SC1090
source "${HOME}/.lakehouse-lab.env"

POLARIS="${POLARIS:-http://localhost:8181}"
REALM="POLARIS"
CATALOG="lakehouse"
BASE_LOCATION="s3://lakehouse/warehouse"
S3_ENDPOINT="http://seaweedfs-all-in-one.storage.svc:8333"

# 1) root 토큰 발급 (OAuth2 client_credentials)
TOKEN=$(curl -sf -X POST "${POLARIS}/api/catalog/v1/oauth/tokens" \
  -H "Polaris-Realm: ${REALM}" \
  -d grant_type=client_credentials -d client_id=root \
  -d client_secret="${POLARIS_ROOT_SECRET}" -d scope=PRINCIPAL_ROLE:ALL | jq -r .access_token)
[ -n "${TOKEN}" ] && [ "${TOKEN}" != "null" ] || { echo "토큰 발급 실패"; exit 1; }

# 관리 API 호출. 2xx와 409(이미 있음)는 성공으로 본다.
mgmt() { # mgmt METHOD PATH [JSON]
  local method=$1 path=$2 body=${3:-} out code
  out=$(mktemp)
  code=$(curl -s -o "$out" -w '%{http_code}' -X "$method" "${POLARIS}/api/management/v1${path}" \
    -H "Authorization: Bearer ${TOKEN}" -H "Polaris-Realm: ${REALM}" \
    -H 'Content-Type: application/json' ${body:+-d "$body"})
  case "$code" in
    2*) echo "  ${code} ${method} ${path}" >&2; cat "$out" ;;
    409) echo "  409 ${method} ${path} (이미 있음)" >&2 ;;
    *) echo "  ${code} ${method} ${path}" >&2; cat "$out" >&2; rm -f "$out"; return 1 ;;
  esac
  rm -f "$out"
}

echo "catalog"
mgmt POST /catalogs "$(cat <<EOF
{"catalog": {
  "name": "${CATALOG}", "type": "INTERNAL", "readOnly": false,
  "properties": {
    "default-base-location": "${BASE_LOCATION}",
    "polaris.config.drop-with-purge.enabled": "true"
  },
  "storageConfigInfo": {
    "storageType": "S3",
    "allowedLocations": ["${BASE_LOCATION}"],
    "endpoint": "${S3_ENDPOINT}",
    "pathStyleAccess": true,
    "stsUnavailable": true,
    "region": "us-east-1"
  }
}}
EOF
)" >/dev/null

echo "catalog roles"
mgmt POST "/catalogs/${CATALOG}/catalog-roles" '{"catalogRole":{"name":"lakehouse_writer"}}' >/dev/null
mgmt POST "/catalogs/${CATALOG}/catalog-roles" '{"catalogRole":{"name":"lakehouse_reader"}}' >/dev/null
mgmt PUT "/catalogs/${CATALOG}/catalog-roles/lakehouse_writer/grants" \
  '{"grant":{"type":"catalog","privilege":"CATALOG_MANAGE_CONTENT"}}' >/dev/null
for p in NAMESPACE_LIST NAMESPACE_READ_PROPERTIES TABLE_LIST TABLE_READ_PROPERTIES TABLE_READ_DATA; do
  mgmt PUT "/catalogs/${CATALOG}/catalog-roles/lakehouse_reader/grants" \
    "{\"grant\":{\"type\":\"catalog\",\"privilege\":\"${p}\"}}" >/dev/null
done

echo "principal roles"
mgmt POST /principal-roles '{"principalRole":{"name":"engineer"}}' >/dev/null
mgmt POST /principal-roles '{"principalRole":{"name":"analyst"}}' >/dev/null
mgmt PUT "/principal-roles/engineer/catalog-roles/${CATALOG}" '{"catalogRole":{"name":"lakehouse_writer"}}' >/dev/null
mgmt PUT "/principal-roles/analyst/catalog-roles/${CATALOG}" '{"catalogRole":{"name":"lakehouse_reader"}}' >/dev/null

# principal 생성(처음) 또는 rotate(재실행) 후 자격 증명을 K8s Secret으로 저장
make_principal() { # make_principal <이름> <principal role> <namespace>
  local name=$1 role=$2 ns=$3 resp
  resp=$(mgmt POST /principals "{\"principal\":{\"name\":\"${name}\"}}")
  if [ -z "$resp" ]; then
    resp=$(mgmt POST "/principals/${name}/rotate")
  fi
  local id secret
  id=$(echo "$resp" | jq -r .credentials.clientId)
  secret=$(echo "$resp" | jq -r .credentials.clientSecret)
  mgmt PUT "/principals/${name}/principal-roles" "{\"principalRole\":{\"name\":\"${role}\"}}" >/dev/null
  kubectl -n "$ns" create secret generic "polaris-${name}" \
    --from-literal=POLARIS_CREDENTIAL="${id}:${secret}" \
    --dry-run=client -o yaml | kubectl apply -f - >/dev/null
  echo "  principal ${name} → secret ${ns}/polaris-${name}"
}

echo "principals"
make_principal spark engineer spark
make_principal trino analyst trino
echo "done"
```

### 3-2. 흐름 — 표의 한 칸이 API 호출 하나

스크립트의 순서는 1장의 권한 표를 **오른쪽(권한)에서 왼쪽(계정)으로** 채우는 순서다.

```mermaid
flowchart LR
    T["① root 토큰"] --> C["② 카탈로그<br>lakehouse"]
    C --> CR["③ catalog role 2개<br>+ privilege 6개"]
    CR --> PR["④ principal role 2개<br>+ catalog role 연결"]
    PR --> PP["⑤ principal 2개<br>+ principal role 연결"]
    PP --> S["⑥ K8s Secret<br>spark/polaris-spark<br>trino/polaris-trino"]

    style T fill:#EF7B4D,color:#fff
    style S fill:#5A45FF,color:#fff
```

| 단계 | API | 호출 수 |
|---|---|---|
| ② 카탈로그 | `POST /catalogs` | 1 |
| ③ catalog role | `POST /catalogs/lakehouse/catalog-roles` | 2 |
| ③ privilege | `PUT /catalogs/lakehouse/catalog-roles/<role>/grants` | 1 + 5 |
| ④ principal role | `POST /principal-roles` | 2 |
| ④ 연결 | `PUT /principal-roles/<role>/catalog-roles/lakehouse` | 2 |
| ⑤ principal | `POST /principals` (또는 `/rotate`) | 2 |
| ⑤ 연결 | `PUT /principals/<name>/principal-roles` | 2 |

모든 관리 API 요청에 `Polaris-Realm: POLARIS` 헤더가 붙는다(9편 2-2의 realm).

### 3-3. 🔦 `mgmt()` — 상태 코드는 화면에, 본문은 변수에

```bash
case "$code" in
  2*) echo "  ${code} ${method} ${path}" >&2; cat "$out" ;;   # 상태 → stderr, 본문 → stdout
  409) echo "  409 ${method} ${path} (이미 있음)" >&2 ;;      # 상태 → stderr, 본문 없음
  *) ...; return 1 ;;                                          # 그 외 → 실패
esac
```

```mermaid
flowchart LR
    M["mgmt POST /principals ..."]
    M -->|"stderr (>&2)<br>'201 POST /principals'"| SCR["터미널 화면"]
    M -->|"stdout<br>응답 JSON"| VAR["resp=$(...)<br>변수에 담김"]

    style VAR fill:#5A45FF,color:#fff
```

- `$(...)`는 **stdout만** 잡는다. 그래서 상태 코드 줄은 `>&2`로 stderr에 보내 **화면에만** 찍히고, 응답 본문은 stdout으로 나가 `resp=$(mgmt POST ...)`처럼 **변수에 담긴다.**
- 본문이 필요 없는 호출은 뒤에 `>/dev/null`을 붙여 본문만 버린다. 상태 줄은 stderr라서 그래도 화면에 보인다.
- `curl -o "$out" -w '%{http_code}'` — 본문은 임시 파일로, 상태 코드만 stdout으로 받아 둘을 나눈다.
- `${body:+-d "$body"}` — `body`가 비어 있으면 **`-d` 옵션 자체가 빠진다.** 본문 없이 보내는 `/rotate` 호출이 이 경우다.

### 3-4. 🔦 409를 성공으로 본다 — 여러 번 실행해도 안전하게

두 번째 실행부터는 카탈로그와 역할이 이미 있어서 `POST`가 **409 Conflict**를 받는다. `mgmt()`는 409를 오류로 보지 않고 `return 0`으로 끝난다. 그래서 `set -e` 아래에서도 스크립트가 멈추지 않는다.

| 응답 | `mgmt()`의 처리 | 의미 |
|---|---|---|
| 2xx | 본문 출력, 성공 | 새로 만들었다 |
| 409 | 본문 없음, **성공** | 이미 있다 → 원하는 상태와 같다 |
| 그 외 | 본문을 stderr로, `return 1` | 진짜 실패 → `set -e`로 스크립트 중단 |

"이미 있다"를 "원하는 상태다"로 해석하는 것이다. [3편 5-2](/posts/Lakehouse-Lab-03-ArgoCD-Helm-Install-and-Secrets/)의 `ensure`(없을 때만 만든다)와 같은 생각이다.

### 3-5. 🔦 principal은 409면 rotate — clientSecret은 한 번만 나온다

`make_principal`은 409를 다르게 다룬다.

```bash
resp=$(mgmt POST /principals "{\"principal\":{\"name\":\"${name}\"}}")
if [ -z "$resp" ]; then                              # 409 → 본문 없음 → resp가 빈 문자열
  resp=$(mgmt POST "/principals/${name}/rotate")     # 새 자격 증명 발급
fi
```

```mermaid
flowchart TB
    A["POST /principals"] -->|"201 처음"| B["응답에 clientId · clientSecret"]
    A -->|"409 이미 있음<br>(resp 빈 문자열)"| C["POST /principals/이름/rotate"]
    C --> D["응답에 새 clientSecret<br>(기존 것은 무효)"]
    B --> K["즉시 K8s Secret에 저장"]
    D --> K

    style K fill:#5A45FF,color:#fff
    style D fill:#4a3a1a,color:#fff
```

- clientSecret은 생성(또는 rotate) 응답에서 **딱 한 번만** 나온다. 나중에 API로 다시 조회할 수 없다.
- 그래서 principal이 이미 있으면 secret을 알아낼 방법이 없다. **새로 발급받는 것(rotate)이 유일한 방법**이다.
- 받자마자 Kubernetes Secret에 저장한다. 스크립트를 벗어나면 그 값은 어디에도 남지 않는다.

> **⚠️ 재실행하면 기존 secret이 무효가 된다.** 이미 돌고 있는 Spark·Trino Pod가 있다면 새 Secret을 다시 읽어야 할 것이다. [3편 6-5](/posts/Lakehouse-Lab-03-ArgoCD-Helm-Install-and-Secrets/)에서 본 대로 env로 읽은 Secret은 Pod 시작 때 한 번만 읽히기 때문이다. 🤔 재실행은 아직 해 보지 않았다.

### 3-6. Secret은 "없으면 만들고, 있으면 갱신"

```bash
kubectl -n "$ns" create secret generic "polaris-${name}" \
  --from-literal=POLARIS_CREDENTIAL="${id}:${secret}" \
  --dry-run=client -o yaml | kubectl apply -f - >/dev/null
```

- `create`는 이미 있으면 실패하고, `apply`는 덮어쓴다. `create --dry-run=client -o yaml`로 YAML만 만들고 `apply`에 넘기면 "없으면 만들고, 있으면 갱신"이 한 줄이 된다. [3편 6-1](/posts/Lakehouse-Lab-03-ArgoCD-Helm-Install-and-Secrets/)의 `create-secrets.sh`와 같은 패턴이다. rotate된 새 값도 이 줄이 덮어쓴다.
- **값 형식 `<clientId>:<clientSecret>`** — Iceberg REST 클라이언트의 `credential` 속성 형식(`id:secret`)에 그대로 넣기 위한 것이다. Lab 6의 Spark, Lab 7의 Trino가 이 Secret을 env로 읽는다.
- **엔진 네임스페이스에 만든다** — Secret은 네임스페이스를 넘어 참조할 수 없다. 그래서 Polaris가 있는 `polaris`가 아니라 **쓰는 쪽**인 `spark`, `trino`에 둔다.

### 3-7. 실행

```bash
# 터미널 1
kubectl -n polaris port-forward svc/polaris 8181:8181

# 터미널 2
scripts/polaris-setup.sh
```

11월 24일 14:55에 실행했다. 실행 화면 원문은 남기지 않았다. 스크립트 구조상 처음 실행하면 대략 이런 모양으로 출력된다.

```
catalog
  2xx POST /catalogs
catalog roles
  2xx POST /catalogs/lakehouse/catalog-roles
  ...
principals
  2xx POST /principals
  ...
  principal spark → secret spark/polaris-spark
  principal trino → secret trino/polaris-trino
done
```

(📺 출력 모양은 스크립트 코드 기준으로 재구성했다. 정확한 상태 코드는 기록하지 않았다.)

---

## 4. API로 확인하기

8181과 8182를 함께 쓰기 위해 `deploy/polaris`로 포워딩했다(6장).

```bash
kubectl -n polaris port-forward deploy/polaris 8181:8181 8182:8182
```

### 4-1. health

```bash
curl -s localhost:8182/q/health | jq -c '{status, checks:[.checks[]|{name,status}]}'
```

```
{"status":"UP","checks":[{"name":"MongoDB connection health check","status":"UP"},
                         {"name":"Database connections health check","status":"UP"}]}
```

`Database connections health check`가 9편에서 연결한 PostgreSQL이다.¹

### 4-2. root 토큰과 카탈로그

```bash
source ~/.lakehouse-lab.env
root_token() { curl -s localhost:8181/api/catalog/v1/oauth/tokens \
  -d grant_type=client_credentials -d client_id=root -d client_secret=$POLARIS_ROOT_SECRET \
  -d scope=PRINCIPAL_ROLE:ALL | jq -r .access_token; }
T=$(root_token)
curl -s localhost:8181/api/management/v1/catalogs -H "Authorization: Bearer $T" | jq '.catalogs[]'
```

```json
{
  "name": "lakehouse",
  "type": "INTERNAL",
  "properties": {
    "polaris.config.drop-with-purge.enabled": "true",
    "default-base-location": "s3://lakehouse/warehouse"
  },
  "storageConfigInfo": {
    "region": "us-east-1",
    "endpoint": "http://seaweedfs-all-in-one.storage.svc:8333",
    "stsUnavailable": true,
    "pathStyleAccess": true,
    "storageType": "S3",
    "allowedLocations": ["s3://lakehouse/warehouse"],
    ...
  }
}
```

2-1에서 보낸 값이 그대로 저장됐다.

### 4-3. 🔦 권한 4단계를 API로 전부 확인

principal, role, grant를 각각 조회해 모으면 이렇다.

```
principals:      ["trino","root","spark"]
principal-roles: ["engineer","service_admin","analyst"]
catalog-roles:   ["catalog_admin","lakehouse_reader","lakehouse_writer"]

grants lakehouse_writer: ["CATALOG_MANAGE_CONTENT"]
grants lakehouse_reader: ["NAMESPACE_LIST","NAMESPACE_READ_PROPERTIES","TABLE_LIST","TABLE_READ_PROPERTIES","TABLE_READ_DATA"]
principal-role engineer → ["lakehouse_writer"]
principal-role analyst  → ["lakehouse_reader"]
principal spark → ["engineer"]
principal trino → ["analyst"]
```

1장의 권한 표가 **한 줄도 빠짐없이** 확인된다. 표의 각 칸이 API 호출 하나였으니, 조회도 칸 단위로 된다.

내가 만들지 않은 것이 두 개 보인다.

| 이름 | 종류 | 언제 생겼나 |
|---|---|---|
| `service_admin` | principal role | 9편 부트스트랩 때 (root에 붙음) |
| `catalog_admin` | catalog role | **카탈로그를 만들 때 Polaris가 자동으로** (엔티티 생성 시각이 `lakehouse`와 같은 14:54:59) |

`catalog_admin`은 root가 새 카탈로그를 관리할 수 있게 해 주는 기본 역할로 보인다. `service_admin`이 `catalog_admin`에 연결되는 구조일 것으로 생각하지만, 🤔 문서를 보고 추정한 것이다.

### 4-4. Secret과 spark 계정 로그인

```bash
kubectl get secret -A | grep -E 'polaris-(spark|trino)'
```

```
spark   polaris-spark   Opaque   1
trino   polaris-trino   Opaque   1
```

두 Secret 모두 14:55 KST에 생성됐다. 이제 root가 아니라 **spark 계정**으로 로그인해 본다.

```bash
SPARK_CRED=$(kubectl -n spark get secret polaris-spark -o jsonpath='{.data.POLARIS_CREDENTIAL}' | base64 -d)
ST=$(curl -s localhost:8181/api/catalog/v1/oauth/tokens -d grant_type=client_credentials \
  -d client_id=${SPARK_CRED%%:*} -d client_secret=${SPARK_CRED#*:} -d scope=PRINCIPAL_ROLE:ALL | jq -r .access_token)
curl -s "localhost:8181/api/catalog/v1/config?warehouse=lakehouse" -H "Authorization: Bearer $ST" | jq -c '{defaults, overrides}'
```

- `${SPARK_CRED%%:*}`는 첫 `:` **앞**(clientId), `${SPARK_CRED#*:}`는 첫 `:` **뒤**(clientSecret)다. 3-6의 `id:secret` 형식을 셸에서 다시 나눈다.

```
{"defaults":{"polaris.config.drop-with-purge.enabled":"true","default-base-location":"s3://lakehouse/warehouse"},
 "overrides":{"namespace-separator":"%1F","prefix":"lakehouse"}}
```

(`endpoints` 배열에는 이 서버가 지원하는 REST 엔드포인트 38개가 나열된다.)

### 4-5. `/config`의 `prefix` — 엔진이 처음 부르는 엔드포인트

Iceberg REST 클라이언트는 연결하면 **가장 먼저 `/config`** 를 호출한다.

```mermaid
sequenceDiagram
    participant E as 엔진 (warehouse=lakehouse)
    participant P as Polaris
    E->>P: GET /api/catalog/v1/config?warehouse=lakehouse
    P-->>E: overrides.prefix = "lakehouse"
    Note over E: 이후 모든 테이블 API 경로에 prefix를 붙인다
    E->>P: GET /api/catalog/v1/lakehouse/namespaces/...
```

- 응답의 `overrides.prefix: lakehouse`를 받은 엔진은 이후 테이블 API 경로에 이 prefix를 붙인다(`/api/catalog/v1/lakehouse/namespaces/...`). 그래서 엔진 설정에는 `warehouse=lakehouse`만 적으면 된다.
- `defaults`에는 2-1에서 카탈로그에 넣은 properties가 그대로 내려온다.
- `namespace-separator: %1F`는 다단계 네임스페이스(`a.b.c`)를 URL 경로 하나에 넣을 때 쓰는 구분자다(제어 문자 0x1F를 URL 인코딩한 것).

spark 계정의 자격 증명으로 **토큰 발급부터 카탈로그 config 조회까지** 정상적으로 됐다. Lab 6의 Spark가 하게 될 첫 단계를 손으로 해 본 셈이다.

---

## 5. 메타스토어에서 보기 — API로 만든 것은 전부 PostgreSQL 한 테이블에

9편 5-5에서 본 `entities` 테이블을 다시 열었다.

```bash
psql -d polaris -c 'select type_code, name from polaris_schema.entities order by type_code, name'
```

```
 type_code |       name
-----------+------------------
         1 | root_container
         2 | root
         2 | spark
         2 | trino
         3 | analyst
         3 | engineer
         3 | service_admin
         4 | lakehouse
         5 | catalog_admin
         5 | lakehouse_reader
         5 | lakehouse_writer
(11 rows)
```

| type_code | 종류 | 행 |
|:---:|---|---|
| 1 | root (realm의 뿌리) | `root_container` |
| 2 | principal | `root`, `spark`, `trino` |
| 3 | principal role | `analyst`, `engineer`, `service_admin` |
| 4 | catalog | `lakehouse` |
| 5 | catalog role | `catalog_admin`, `lakehouse_reader`, `lakehouse_writer` |

- 9편에서 3행이던 테이블이 **11행**이 됐다. 이번에 8개가 생겼고, 생성 시각은 모두 14:54:59~14:55:00이다.
- type_code 숫자가 1장의 개념에 그대로 대응한다. **API로 만든 모든 객체가 PostgreSQL 한 테이블에 있다.**
- Lab 6에서 네임스페이스와 테이블을 만들면 다른 type_code로 이 테이블에 추가될 것이다(🤔 예상).

```bash
psql -d polaris -c 'select count(*) from polaris_schema.grant_records'
```

```
 15
```

권한 **연결**은 `grant_records`에 있다. 스크립트가 만든 연결은 privilege 6개, principal role → catalog role 2개, principal → principal role 2개로 **10개**다. 나머지 5개는 부트스트랩과 카탈로그 생성 때 Polaris가 만든 기본 연결(`service_admin`, `catalog_admin` 쪽)로 보인다(🤔 하나씩 확인하지는 않았다).

Lab 12 훈련 3의 **"Polaris DB가 죽으면 카탈로그 전체가 멈춘다"** 가 무슨 뜻인지 여기서 보인다. 카탈로그, 계정, 권한, 그리고 앞으로 만들 테이블의 포인터까지 전부 이 DB에 있다.

---

## 6. 삽질 — 가이드의 port-forward 명령이 실패한다

### 6-1. 증상

가이드 30쪽대로 실행하면 8182 포워딩이 되지 않는다.

```bash
kubectl -n polaris port-forward svc/polaris 8181:8181 8182:8182
```

Service `polaris`에 8182 포트가 없다는 오류가 난다. kubectl은 보통 `Service polaris does not have a service port 8182` 같은 형태로 알려 준다(🤔 정확한 문구는 기록하지 않았다).

### 6-2. 원인 — 포트가 Service 두 개로 나뉘어 있다

9편 4-6에서 본 그대로다. Polaris 차트는 API와 관리 포트를 **서로 다른 Service**로 만든다.

```bash
kubectl -n polaris get svc
```

```
polaris        ClusterIP   10.96.58.121   8181/TCP   ← REST API
polaris-mgmt   ClusterIP   None           8182/TCP   ← 관리 포트 (health, metrics), headless
```

`svc/polaris`에는 8181밖에 없으니 8182를 요청하면 실패한다. 가이드에서 틀린 곳은 30쪽 "3. 카탈로그와 권한 설정" 끝과 부록 114쪽이다. 같은 가이드의 28쪽 스크립트 주석과 109쪽(Lab 12 훈련 2)은 맞게 되어 있다(`svc/polaris 8181:8181`, `deploy/polaris 8182:8182`).

### 6-3. 해결 — 대상별 비교

| 명령 | 열리는 포트 | 쓸 때 |
|---|---|---|
| `port-forward svc/polaris 8181:8181` | 8181 | `polaris-setup.sh` 실행 (8181만 쓴다) |
| `port-forward svc/polaris-mgmt 8182:8182` | 8182 | health·metrics만 볼 때 |
| `port-forward deploy/polaris 8181:8181 8182:8182` | 8181 + 8182 | 둘 다 한 번에 (Pod로 직접) |
| ~~`port-forward svc/polaris 8181:8181 8182:8182`~~ | ❌ 실패 | 가이드 30쪽의 오타 |

```mermaid
flowchart LR
    subgraph SVC["Service"]
      S1["polaris<br>8181"]
      S2["polaris-mgmt<br>8182 (headless)"]
    end
    subgraph POD["Polaris Pod"]
      P1["8181 API"]
      P2["8182 management"]
    end
    K1["port-forward svc/polaris"] -->|"selector로 Pod 선택"| P1
    K2["port-forward svc/polaris-mgmt"] -->|"selector로 Pod 선택"| P2
    K3["port-forward deploy/polaris"] --> P1
    K3 --> P2
    S1 -.-> P1
    S2 -.-> P2

    style K3 fill:#0a3a1a,color:#fff
```

**headless Service(`ClusterIP: None`)라도 port-forward는 된다.** `kubectl port-forward svc/...`는 원래 Service의 ClusterIP를 거치지 않는다. kubectl이 Service의 selector로 **Pod 하나를 골라 그 Pod에 직접** 연결한다. Service는 "어느 Pod로, 어느 포트로"를 정하는 데만 쓰인다. 그래서 `svc/polaris`로는 Service에 정의된 8181만 쓸 수 있고, `deploy/polaris`로 가면 Pod의 두 포트를 모두 쓸 수 있다.

### 6-4. 교훈

- 가이드 명령이 실패하면 **`kubectl get svc`로 실제 포트부터** 본다.
- 정답 저장소(`ref/`)의 스크립트 주석과 가이드 본문이 다를 때는 어느 쪽이 맞는지 직접 확인한다. 이번엔 스크립트 주석이 맞았다.

---

## 7. 설계 고민 — 이 설정은 왜 GitOps가 아니라 스크립트인가

지금까지 거의 모든 것을 Argo CD로 배포했는데, 이번 편은 스크립트다.

```mermaid
flowchart TB
    subgraph GIT["Argo CD로 관리 (Kubernetes 리소스)"]
      G1["Polaris 서버 Deployment · Service<br>polaris-db Cluster …"]
    end
    subgraph API["스크립트로 관리 (Polaris API 안의 상태)"]
      A1["카탈로그 · 역할 · principal · grant"]
      A2["clientSecret<br>(응답에서 한 번만 나옴)"]
    end
    A2 -->|"받자마자 저장"| SEC["K8s Secret<br>spark/polaris-spark<br>trino/polaris-trino"]

    style GIT fill:#0a3a1a,color:#fff
    style API fill:#1a2a3a,color:#fff
    style SEC fill:#5A45FF,color:#fff
```

- **Kubernetes 리소스가 아니다.** 카탈로그와 역할은 Polaris REST API 안에 있는 상태다. Argo CD는 Kubernetes 리소스를 apply하는 도구라서 이것을 직접 관리할 수 없다.
- **Git에 선언할 수 없는 값이 있다.** principal의 clientSecret은 생성 응답에서 한 번만 나온다. 미리 정해서 Git에 적어 둘 수 없다.
- 그래서 **"idempotent 스크립트 + 결과는 K8s Secret"** 으로 처리했다. 스크립트가 원하는 상태를 맞추고(409 = 이미 맞음), 한 번만 나오는 값은 Kubernetes 쪽으로 넘긴다.
- 실무에서는 Terraform provider나 별도 오퍼레이터로 이 설정을 선언적으로 관리하는 방법도 고려할 만하다(🤔 조사하지 않았다).

9편의 부트스트랩 Job과 비슷한 판단이다. 9편은 "한 번만 성공하는 작업"이라 GitOps 밖에 뒀고, 이번엔 "Kubernetes 밖의 상태"라서 GitOps 밖에 뒀다.

---

## 8. 이번 편에서 추가된 것

```
practice/
└── scripts/polaris-setup.sh   # 추가
```

클러스터에만 생긴 것: Polaris 엔티티 8개(카탈로그 1, catalog role 3, principal role 2, principal 2)와 Secret `spark/polaris-spark`, `trino/polaris-trino`.

---

## 📝 이번 편 요약

```
권한 모델
├─ 🔦 principal → principal role → catalog role → privilege
│    spark → engineer → lakehouse_writer → CATALOG_MANAGE_CONTENT
│    trino → analyst  → lakehouse_reader → 읽기 권한 5개
├─ principal role = 직무(카탈로그 무관), catalog role = 카탈로그 안에서만
└─ OAuth2 client_credentials → JWT (HS256, 1시간), scope=PRINCIPAL_ROLE:ALL

카탈로그 저장소 설정
├─ INTERNAL · default-base-location · allowedLocations
├─ endpoint = SeaweedFS 내부 주소 (6편), pathStyleAccess (6편 5장)
└─ 🔦 stsUnavailable: true = credential vending 끔
     → 엔진이 장기 S3 키 보유 → Polaris 권한은 메타데이터만 막는다

polaris-setup.sh
├─ mgmt(): 상태 코드 → stderr(화면), 본문 → stdout(변수)
├─ 🔦 409 = 이미 있음 = 성공 → 여러 번 실행해도 안전
├─ principal은 409면 rotate (clientSecret은 한 번만 나온다)
└─ create --dry-run | apply → 엔진 네임스페이스에 Secret (id:secret)

확인
├─ API 조회로 4단계 전부 확인, catalog_admin은 카탈로그 생성 시 자동
├─ spark 계정 → /config → prefix=lakehouse
└─ entities 11행 (type_code 1~5), grant_records 15행

삽질
└─ 가이드 port-forward 오타: 8182는 polaris-mgmt에 있다 → deploy/polaris로 두 포트
```

| 개념 | 한 줄 정의 |
|---|---|
| **principal** | OAuth2 `client_id`/`client_secret`을 가진 사람 또는 서비스 계정 |
| **principal role** | 계정에 붙는 직무 단위 역할. 카탈로그와 무관하다 |
| **catalog role** | 특정 카탈로그 안에서만 의미가 있는 역할. privilege가 붙는 곳 |
| **privilege** | 카탈로그·네임스페이스·테이블에 대해 허용된 동작 |
| **`CATALOG_MANAGE_CONTENT`** | 카탈로그 안의 네임스페이스·테이블을 만들고 고치고 지우는 권한 (권한 관리는 제외) |
| **client_credentials** | 프로그램이 자기 자격 증명으로 액세스 토큰을 받는 OAuth2 방식 |
| **JWT** | 서명된 JSON 토큰. Polaris는 HS256(대칭 키)으로 서명한다 |
| **credential vending** | 카탈로그가 STS로 테이블 경로 전용 임시 S3 자격 증명을 엔진에 나눠 주는 기능 |
| **STS** | AWS의 임시 자격 증명 발급 서비스 |
| **path-style** | `http://endpoint/버킷/키` 형태의 S3 주소 |
| **`/config` prefix** | 엔진이 이후 테이블 API 경로에 붙일 카탈로그 식별자 |
| **idempotent** | 여러 번 실행해도 결과가 같은 성질 |
| **rotate** | 자격 증명을 새로 발급하고 기존 것을 무효로 만드는 것 |

---

## 💭 느낀 점

**1. 권한 4단계는 처음엔 과해 보였다.**

계정 두 개에 권한을 주는데 역할을 네 개나 만드는 게 번거로웠다. 그런데 카탈로그가 부서별로 늘고 분석가가 열 명이 되는 상황을 상상하니, **"계정엔 직무만, 권한은 카탈로그 역할에"** 가 관리하기 쉬운 구조라는 게 보였다. 사람이 바뀌면 계정의 role만, 카탈로그가 바뀌면 catalog role만 건드리면 된다.

**2. "한 번만 보여 준다"가 스크립트 설계를 정했다.**

clientSecret을 다시 볼 수 없으니, 받자마자 Secret에 저장하고, 이미 있으면 rotate할 수밖에 없다. 409를 성공으로 보는 `mgmt()`, stdout과 stderr를 나눈 출력까지, 자동화 스크립트를 **여러 번 실행해도 안전하게** 짜는 방법을 하나씩 배웠다.

**3. credential vending을 끄면 권한은 메타데이터에서만 지켜진다.**

trino에 읽기 권한만 줬는데, 정작 trino가 가진 S3 키로는 쓰기가 된다. RBAC 표만 보면 완벽해 보이지만, 데이터 경로까지 보면 빈틈이 있다. 고객사 스토리지가 **STS를 지원하는지**가 설계 질문이 된다는 걸 알게 됐다.

**4. 가이드도 틀릴 수 있다.**

명령이 실패하면 `kubectl get svc`부터. 9편에서 "포트가 왜 둘로 나뉘나"를 정리해 둔 덕분에 원인을 바로 찾았다.

---

## 🔗 다음 편 예고

Lab 5의 부수고 고치기(401과 403 구분하기, 부트스트랩 두 번 실행하기 등)를 해 보거나, 바로 **Lab 6으로 넘어가 Spark에서 첫 Iceberg 테이블**을 만들 예정이다. 어느 쪽이든 이번 편에서 만든 `polaris-spark` Secret이 처음으로 쓰이게 된다.

---

## 📚 참고

- [Apache Polaris — Access Control (principal, principal role, catalog role, privilege)](https://polaris.apache.org/)
- [Apache Polaris — Management API](https://polaris.apache.org/)
- [Apache Iceberg — REST Catalog spec (`/v1/config`, `/v1/oauth/tokens`, prefix)](https://iceberg.apache.org/rest-catalog-spec/)
- [RFC 6749 §4.4 — OAuth 2.0 Client Credentials Grant](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4)
- [RFC 7519 — JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519)
- [AWS — Virtual hosting of buckets (virtual-hosted vs path-style)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html)
- [Kubernetes — Use Port Forwarding to Access Applications in a Cluster](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)

¹ health 결과에 `MongoDB connection health check`도 `UP`으로 나온다. 이 실습은 MongoDB를 쓰지 않는다. Polaris에 들어 있는 기본 health check 중 하나로 보이지만, 왜 나오는지는 확인하지 못했다(🤔).

> Service 포트 구성, `deploy/polaris`로 두 포트 포워딩, health `UP`, root 토큰 발급, 카탈로그 설정, principal·role·grant 연결, `polaris-spark`·`polaris-trino` Secret(14:55 KST 생성), spark 계정 토큰으로 `/config` 조회, `entities` 11행·`grant_records` 15행·엔티티 생성 시각, JWT 헤더와 수명은 직접 확인한 결과다. 이 출력은 실습 뒤 같은 클러스터를 다시 조회해 모은 것으로, 실습 당시와 상태는 같다. `polaris-setup.sh` 실행 화면은 원문을 남기지 않아 스크립트 코드 기준으로 재구성했다. credential vending과 `X-Iceberg-Access-Delegation` 헤더는 가이드 설명 기준이다. 스크립트 재실행 시 409 처리와 rotate 동작, `catalog_admin`·`service_admin`의 연결 구조, `grant_records` 15행의 나머지 5행, health의 MongoDB 항목, port-forward 오류 문구, Lab 6 이후 `entities`에 저장되는 방식은 확인하지 않았다. 루트 비밀번호, principal 자격 증명, 액세스 토큰 원문, JWT의 식별자 claim은 글에 넣지 않았다.
