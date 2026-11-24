---
title: "[로컬 레이크하우스 #9] Apache Polaris 띄우기 — Iceberg REST 카탈로그 서버와 메타스토어 부트스트랩 (+ 맥을 바꿨더니 Argo CD가 텅 비었던 이유)"
date: 2026-11-24 00:30:00 +0900
categories: [Data-Engineering, Lakehouse]
tags: [apache-polaris, apache-iceberg, iceberg-rest-catalog, data-catalog, argocd, helm, quarkus, cloudnativepg, gitops]
mermaid: true
render_with_liquid: false
---

## 📚 들어가며

[8편](/posts/Lakehouse-Lab-08-CNPG-Polaris-DB-Cluster/)에서 CloudNativePG로 Polaris가 쓸 PostgreSQL(`polaris-db`)을 만들었다. 이번 편은 그 DB를 쓰는 쪽, **Apache Polaris 서버**다. Lab 5의 전반부로, 서버를 띄우고 메타스토어를 초기화(부트스트랩)하는 데까지 간다.

- **카탈로그가 하는 일** — Spark·Trino는 Polaris에 **"이 테이블의 현재 메타데이터 파일이 어디 있나"와 권한만** 묻는다. 데이터 파일(Parquet)은 S3에 직접 쓰고 읽는다. 그래서 Polaris에 필요한 것은 상태를 저장할 DB(PostgreSQL)와 메타데이터 파일용 S3 자격 증명, 이 두 가지다.
- **values에는 참조만 있다** — `values/polaris.yaml`에는 비밀 **값**이 하나도 없다. "어느 Secret의 어느 키"라는 **참조**만 있다. CNPG가 만든 `polaris-db-app`, `create-secrets.sh`가 만든 `polaris-s3`·`polaris-token-broker`를 키 이름으로 연결한다.
- **서버와 초기화를 나눈다** — 서버를 띄우는 일은 Argo CD가 하고, 메타스토어를 초기화하는 일은 kubectl로 실행하는 **1회성 Job**이 한다. 일부러 나눈 것이다.

그 전에 일이 하나 있었다. 실습 환경을 **새 맥북으로 옮겼는데 Argo CD UI가 텅 비어 있었다.** 원인은 단순했고, 덕분에 "루트 앱 하나로 복구되는 클러스터"를 실제로 써 볼 수 있었다(3장).

| | 가이드 | 내 practice |
|---|---|---|
| 앱 켜기 | `apps-disabled/polaris.yaml`을 `git mv`로 `apps/`에 옮긴다 | `apps/polaris.yaml`, `values/polaris.yaml`을 직접 작성. 8편의 `CHANGE-ME` 실수를 겪어서 이번엔 repoURL을 처음부터 내 저장소로 적었다 |
| `AWS_REGION` | `us-east-1` | `ap-northeast-2` (6장) |

> **이번 편 학습 지도**
>
> ```
> 개념 (1~2장)                 복구 (3장)                서버 (4장)                    부트스트랩 (5장)
> ────────────                 ──────────                ──────────                    ────────────────
> 카탈로그 = 최신 metadata.json  새 맥북, Argo CD 텅 빔     multi-source Helm 앱           admin tool Job
>   위치를 원자적으로 바꾸는 곳🔦  root.yaml 한 줄로 복구    🔦 values엔 Secret "참조"만     $(VAR) 변수 치환 🔦
> Iceberg REST spec · Polaris                             env / 파일 마운트로 연결        왜 Argo CD hook이 아닌가
> realm · 메타스토어 · 토큰 브로커                          8181 API / 8182 관리 포트       DB에 생긴 테이블 8개
> ```

---

## 1. 데이터 카탈로그는 왜 필요한가 — Iceberg 관점

### 1-1. Iceberg 테이블은 S3 위의 파일 묶음이다

Iceberg 테이블은 S3에 놓인 파일들로 이뤄진다.

| 파일 | 내용 |
|---|---|
| **데이터 파일** (Parquet) | 실제 행 데이터 |
| **manifest 파일** | 어떤 데이터 파일이 이 스냅샷에 속하는지, 파일별 통계 |
| **`metadata.json`** | 테이블의 스키마, 파티션 정보, **스냅샷 목록** |

테이블에 쓸 때마다 **새 `metadata.json`이 생긴다.** 이전 파일을 고치지 않고 새 파일을 하나 더 쓰는 방식이다. 그러면 S3에는 `v1.metadata.json`, `v2.metadata.json`, … 이 쌓이고, 질문이 하나 생긴다.

> **"지금 이 테이블의 최신 `metadata.json`은 어느 것인가?"**

S3에 파일만 있어서는 답할 수 없다. 이 답을 **원자적으로** 기록해 두는 곳이 필요하고, 그게 **카탈로그**다.

```mermaid
flowchart LR
    CAT["카탈로그<br>lakehouse.db.orders<br>→ v3.metadata.json"]
    subgraph S3["S3 (SeaweedFS)"]
      M1["v1.metadata.json"]
      M2["v2.metadata.json"]
      M3["v3.metadata.json ✅ 현재"]
      MF["manifest 파일들"]
      D["Parquet 데이터 파일들"]
      M3 --> MF --> D
    end
    CAT -->|"포인터 하나"| M3

    style CAT fill:#5A45FF,color:#fff
    style M3 fill:#0a3a1a,color:#fff
```

(테이블 이름과 파일 이름은 설명을 위한 예시다.)

### 1-2. 🔦 동시 커밋 — compare-and-swap

두 엔진이 같은 테이블에 **동시에** 커밋하면 어떻게 될까. 둘 다 `v2`를 보고 각자 `v3`를 만들었다. 카탈로그는 **"현재 포인터가 내가 본 `v2`일 때만 내 `v3`로 바꿔라"** 라는 요청(compare-and-swap)을 받아 **한쪽만 성공**시킨다. 진 쪽은 최신 상태를 다시 읽고 재시도한다.

```mermaid
sequenceDiagram
    participant A as Spark
    participant C as 카탈로그
    participant B as 다른 엔진
    A->>C: 현재 v2면 → v3-a로 바꿔 줘
    B->>C: 현재 v2면 → v3-b로 바꿔 줘
    C-->>A: ✅ 성공 (포인터 = v3-a)
    C-->>B: ❌ 실패 (이미 v2가 아님)
    B->>C: 최신(v3-a) 다시 읽고 재시도
```

이 덕분에 **S3 위의 파일 묶음이 트랜잭션이 있는 테이블처럼** 동작한다. 카탈로그는 데이터를 들고 있지 않다. **포인터 하나와 그것을 바꾸는 규칙**을 들고 있다.

### 1-3. 그래서 Polaris에 필요한 것은 두 가지다

```mermaid
flowchart LR
    SP["Spark<br>(쓰기)"]
    TR["Trino<br>(읽기)"]
    POL["Polaris<br>Iceberg REST 카탈로그"]
    PG[("PostgreSQL<br>polaris-db<br>카탈로그 상태")]
    S3[("S3 (SeaweedFS)<br>metadata.json<br>manifest · Parquet")]

    SP -->|"① 테이블 위치·권한 질의<br>④ 커밋 (포인터 교체)"| POL
    TR -->|"① 테이블 위치·권한 질의"| POL
    POL -->|"포인터 · principal · grant 저장"| PG
    POL -->|"metadata.json 읽기/쓰기"| S3
    SP ==>|"② Parquet 직접 쓰기"| S3
    TR ==>|"② Parquet 직접 읽기"| S3

    style POL fill:#5A45FF,color:#fff
    style PG fill:#00875A,color:#fff
    style S3 fill:#00875A,color:#fff
```

- 엔진은 Polaris에 **메타데이터 위치와 권한**만 묻는다. 무거운 데이터 파일은 **S3와 직접** 주고받는다. Polaris를 거치지 않는다.
- Polaris는 자기 상태(포인터, 계정, 권한)를 **PostgreSQL**에 저장한다 → 8편의 `polaris-db`.
- Polaris는 `metadata.json`을 직접 읽고 쓰기도 하므로 **S3 자격 증명**이 필요하다 → 3편의 `polaris-s3`.

이번 편 values의 `persistence`와 `storage` 블록이 정확히 이 두 가지다(4장).

---

## 2. Iceberg REST 카탈로그와 Apache Polaris

### 2-1. REST Catalog spec과 Polaris

Iceberg는 카탈로그와 엔진 사이의 **HTTP API 규격**(REST Catalog spec)을 정해 두었다. Polaris는 이 규격을 구현한 서버이고, 여기에 두 가지를 더했다.

- **principal·role 기반 권한 관리(RBAC)** — 누가 어느 카탈로그·네임스페이스·테이블에 무엇을 할 수 있는지
- **관리 API**(`/api/management/v1`) — 카탈로그, principal, role을 만들고 권한을 주는 API

엔진은 **Polaris 전용 코드 없이** 표준 Iceberg REST 클라이언트로 붙는다. 이 실습에서는 Lab 6~7에서 Spark와 Trino가 같은 테이블을 공유하게 된다. 가이드는 이 Lab을 채용공고의 "데이터 카탈로그 및 거버넌스 서비스 구축"에 해당한다고 설명한다.

### 2-2. 이번 편에 나오는 Polaris 용어

| 용어 | 뜻 | 이 실습에서 |
|---|---|---|
| **Realm** | Polaris 안의 최상위 격리 단위. 일종의 테넌트. realm마다 principal과 카탈로그가 따로 있다. 요청할 때 `Polaris-Realm` 헤더로 고른다 | `POLARIS` 하나만 쓴다 |
| **메타스토어** (persistence) | Polaris 자신의 상태(카탈로그, principal, role, grant, 테이블별 최신 메타데이터 위치)를 저장하는 DB | `relational-jdbc` 타입 + 8편의 PostgreSQL |
| **토큰 브로커** (token broker) | OAuth2 `client_credentials` 요청을 받으면 Polaris가 **직접 JWT 액세스 토큰을 발급**하고, 이후 요청에서 그 토큰을 검증하는 부분 | 서명 키를 Secret으로 고정 (2-3) |
| **부트스트랩** | 비어 있는 메타스토어에 테이블을 만들고 realm과 root 계정을 넣는 최초 1회 작업 | `apache/polaris-admin-tool` Job (5장) |

### 2-3. 토큰 서명 키를 왜 Secret으로 고정하나

values 주석에 이유가 있다. 서명 키를 지정하지 않으면 **Pod마다 키를 새로 만든다.**

```mermaid
flowchart TB
    subgraph NO["❌ 키를 지정하지 않으면"]
      direction LR
      P1["Pod 재시작"] --> K1["새 키 생성"] --> X1["기존 토큰 전부 무효"]
      P2["Pod 2개"] --> K2["서로 다른 키로 서명"] --> X2["A가 준 토큰을 B가 거부"]
    end
    subgraph YES["✅ Secret으로 고정"]
      direction LR
      S["polaris-token-broker<br>symmetric.key"] --> Q1["모든 Pod가 같은 키"] --> OK["재시작·확장해도 토큰 유효"]
    end

    style NO fill:#4a1a1a,color:#fff
    style YES fill:#0a3a1a,color:#fff
```

키는 [3편 6-3](/posts/Lakehouse-Lab-03-ArgoCD-Helm-Install-and-Secrets/)의 `create-secrets.sh`가 `polaris-token-broker` Secret(키 `symmetric.key`)으로 이미 만들어 두었다.

---

## 3. 시작 전에 — 새 맥북에서 Argo CD가 텅 비었다

### 3-1. 증상

Lab 4까지는 다른 컴퓨터에서 진행했다. 저장소 파일을 이 맥북으로 그대로 옮기고 `scripts/kind-up.sh`, `scripts/create-secrets.sh`, Argo CD Helm 설치까지 했다. 그런데 Argo CD UI의 Applications가 비어 있었다.

```
$ kubectl get applications -A
No resources found          ← root 앱조차 없음
```

처음엔 **"`apps/`에 파일이 처음부터 들어 있으면 Argo CD가 인식을 못 하나?"** 를 의심했다. 아니었다.

### 3-2. 원인 — `bootstrap/root.yaml`을 apply하지 않았다

[4편 2-3](/posts/Lakehouse-Lab-04-ArgoCD-App-of-Apps-Metrics-Server/)에서 정리한 그대로다. **Argo CD는 내 맥의 로컬 디렉터리를 보지 않는다.** Application 리소스가 가리키는 **GitHub 저장소**를 본다. Helm으로 Argo CD만 설치한 상태에서는 "무엇을 봐야 하는지" 알려 주는 Application이 **하나도 없다.**

```mermaid
flowchart TB
    H["kubectl apply -f bootstrap/root.yaml<br>사람이 하는 유일한 apply"] --> R["root 앱"]
    R -->|"GitHub main의 apps/ 읽음"| A["apps/*.yaml"]
    A --> M1["metrics-server"]
    A --> M2["seaweedfs"]
    A --> M3["cnpg-operator"]
    A --> M4["polaris-db"]
    M1 & M2 & M3 & M4 -->|"각자 values/ · manifests/ 배포"| K["Lab 4까지의 클러스터 상태"]

    style H fill:#EF7B4D,color:#fff
    style R fill:#5A45FF,color:#fff
    style K fill:#0a3a1a,color:#fff
```

### 3-3. 해결

```bash
kubectl apply -f bootstrap/root.yaml
kubectl -n argocd get applications
```

```
NAME             SYNC STATUS   HEALTH STATUS
cnpg-operator    Synced        Healthy
metrics-server   Synced        Healthy
polaris-db       Synced        Healthy
root             Synced        Healthy
seaweedfs        Synced        Healthy
```

(polaris를 켜기 전 상태를 재구성한 목록이다. 지금 조회하면 polaris까지 6개가 나온다.)

**한 줄로 Lab 4까지(metrics-server, SeaweedFS, CNPG, polaris-db) 돌아왔다.** `apps/`에 파일이 처음부터 들어 있는 건 문제가 아니라 **GitOps의 장점**이었다. 가이드가 1주차 산출물로 말한 "루트 앱 하나로 복구되는 클러스터"를 컴퓨터를 바꾸면서 실제로 써 본 셈이다.

### 3-4. 알아 둘 점

- **동기화 순서.** 앱 여러 개가 한꺼번에 동기화되면 `polaris-db`(CNPG `Cluster` CRD 필요)가 `cnpg-operator`보다 먼저 시도될 수 있다([7편 5-3](/posts/Lakehouse-Lab-07-GitOps-Repo-Layout-and-Operators/)). 이번엔 문제없이 Healthy가 됐다. 순서를 보장하려면 sync-wave 어노테이션이나 `syncPolicy.retry`를 쓰는 방법이 있다. 🤔 조사만 했고 적용하지는 않았다.
- **이사할 때 옮길 것은 두 가지다.** 저장소(GitHub에 있음)와 **`~/.lakehouse-lab.env`(Git 밖)**. env 파일이 없으면 `create-secrets.sh`가 비밀 값을 **새로 만든다**([3편 5-2](/posts/Lakehouse-Lab-03-ArgoCD-Helm-Install-and-Secrets/)의 `ensure`). 처음부터 다시 시작하는 실습이라면 괜찮다. 하지만 기존 데이터를 살려야 하는 상황이라면 **비밀 값이 바뀌는 것 자체가 장애**다. 기존 S3 데이터와 DB에 새 자격 증명으로는 접근할 수 없기 때문이다.

---

## 4. Polaris 서버 켜기

### 4-1. Application — `apps/polaris.yaml`

[7편](/posts/Lakehouse-Lab-07-GitOps-Repo-Layout-and-Operators/)의 **A 타입(Helm 차트형)** 이고, [4편 3-2](/posts/Lakehouse-Lab-04-ArgoCD-App-of-Apps-Metrics-Server/)의 **multi-source** 구조다.

```yaml
# apps/polaris.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: polaris
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  sources:
    - repoURL: https://downloads.apache.org/polaris/helm-chart   # 차트는 Apache 공식 저장소에서
      chart: polaris
      targetRevision: 1.8.0
      helm:
        releaseName: polaris
        valueFiles:
          - $values/values/polaris.yaml                         # values는 내 Git 저장소에서
    - repoURL: https://github.com/<GITHUB_ID>/lakehouse-lab.git
      targetRevision: main
      ref: values                                               # ← 이 소스에 'values'라는 별명을 붙임
  destination:
    server: https://kubernetes.default.svc
    namespace: polaris
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

8편에서 "multi-source 앱은 repoURL이 두 개라 하나를 놓칠 수 있다"고 적었다. 이번에는 두 번째 소스의 repoURL을 처음부터 내 저장소로 적었고, **커밋 한 번에 정상 배포**됐다.

```
$ kubectl -n argocd get application polaris  (배포 히스토리)
revisions: ["1.8.0", "6b868ee"]   deployedAt: 2026-11-24T02:12:59Z (11:12:59 KST)
```

리비전이 **두 개** 기록된다. 소스 1의 차트 버전(`1.8.0`)과 소스 2의 Git 커밋(`6b868ee`)이다. 차트를 올렸는지 values를 바꿨는지가 히스토리에서 따로 보인다.

### 4-2. values — `values/polaris.yaml`

```yaml
# values/polaris.yaml
image:
  tag: "1.8.0"

# 메타스토어: CNPG가 만든 Secret(polaris-db-app)을 그대로 쓴다.
persistence:
  type: relational-jdbc
  relationalJdbc:
    secret:
      name: polaris-db-app
      username: username     # ← 오른쪽은 전부 Secret 안의 "키 이름"
      password: password
      jdbcUrl: jdbc-uri

# Polaris 서버가 메타데이터 파일을 읽고 쓸 때 쓰는 S3 자격 증명
storage:
  secret:
    name: polaris-s3
    awsAccessKeyId: access-key
    awsSecretAccessKey: secret-key

# 토큰 서명 키를 Secret으로 고정한다.
authentication:
  tokenBroker:
    type: symmetric-key
    secret:
      name: polaris-token-broker
      symmetricKey:
        secretKey: symmetric.key

realmContext:
  realms:
    - POLARIS

extraEnv:
  - name: AWS_REGION
    value: ap-northeast-2        # ← 가이드는 us-east-1 (6장)
  # S3 호환 스토리지에서 AWS SDK v2 기본 체크섬 헤더로 인한 오류를 피한다
  - name: AWS_REQUEST_CHECKSUM_CALCULATION
    value: when_required
  - name: AWS_RESPONSE_CHECKSUM_VALIDATION
    value: when_required

resources:
  requests: {cpu: 200m, memory: 512Mi}
  limits: {memory: 1Gi}
```

| 블록 | 하는 일 | 1장과의 연결 |
|---|---|---|
| `persistence` | 메타스토어를 PostgreSQL로 | 카탈로그 상태 저장소 |
| `storage` | Polaris가 S3에 접근할 자격 증명 | `metadata.json` 읽기/쓰기 |
| `authentication.tokenBroker` | 토큰 서명 키 | 2-3 |
| `realmContext` | 쓸 realm 목록 | `POLARIS` 하나 |
| `extraEnv` | AWS SDK 동작 조정 | S3 호환 스토리지(SeaweedFS) 대응 |

### 4-3. 🔦 `awsAccessKeyId: access-key`의 `access-key`는 어디서 온 값인가

공부하면서 가장 헷갈렸던 부분이다. `access-key`는 **값이 아니라 Secret `polaris-s3` 안의 키 이름**이다. 세 단계로 이어진다.

1. `create-secrets.sh`가 `S3_SECRET_KEY` 등을 무작위로 만들어 `~/.lakehouse-lab.env`에 저장한다.
2. 같은 스크립트가 `secret polaris polaris-s3 --from-literal=access-key=... --from-literal=secret-key=...`로 Secret을 만든다([3편 6-2](/posts/Lakehouse-Lab-03-ArgoCD-Helm-Install-and-Secrets/)).
3. 차트가 그 **키 이름**을 받아 Pod 환경 변수로 연결한다.

`persistence` 블록도 구조가 같다. 다른 것은 **Secret을 만든 주체**뿐이다.

```mermaid
flowchart LR
    subgraph MAKER["누가 만들었나"]
      CNPG["CNPG 오퍼레이터<br>(8편)"]
      SCR["create-secrets.sh<br>(3편)"]
    end
    subgraph SEC["Secret (polaris 네임스페이스)"]
      S1["polaris-db-app<br>username · password · jdbc-uri"]
      S2["polaris-s3<br>access-key · secret-key"]
      S3["polaris-token-broker<br>symmetric.key"]
    end
    V["values/polaris.yaml<br>(Git, 값 없음)<br>Secret 이름 + 키 이름"]
    subgraph POD["Polaris Pod"]
      ENV["환경 변수<br>quarkus.datasource.*<br>polaris.storage.aws.*"]
      FILE["파일 마운트<br>/deployments/config/symmetric.key"]
    end

    CNPG --> S1
    SCR --> S2
    SCR --> S3
    V -.->|"참조"| S1
    V -.->|"참조"| S2
    V -.->|"참조"| S3
    S1 -->|"secretKeyRef"| ENV
    S2 -->|"secretKeyRef"| ENV
    S3 -->|"projected volume"| FILE

    style V fill:#5A45FF,color:#fff
    style CNPG fill:#00875A,color:#fff
    style SCR fill:#EF7B4D,color:#fff
```

Git에 올라가는 values에는 **참조만** 두고, 값은 Git 밖에 둔다. 그래서 저장소를 public으로 둬도 된다. 3편의 **"Secret의 key 이름은 쓰는 쪽과의 약속"** 이 다시 나온다. `polaris-s3`는 내가 Polaris 차트에 맞춰 키 이름을 정했고, `polaris-db-app`은 반대로 CNPG가 정한 키 이름에 내 values를 맞췄다(8편 4-2).

### 4-4. 차트가 실제로 바꿔 놓은 모습

Deployment를 조회해 보면 values의 참조가 이렇게 풀려 있다.

```
env polaris.storage.aws.access-key   ← secretKeyRef polaris-s3 / access-key
env polaris.storage.aws.secret-key   ← secretKeyRef polaris-s3 / secret-key
env quarkus.datasource.username      ← secretKeyRef polaris-db-app / username
env quarkus.datasource.password      ← secretKeyRef polaris-db-app / password
env quarkus.datasource.jdbc.url      ← secretKeyRef polaris-db-app / jdbc-uri
env AWS_REGION, AWS_REQUEST_CHECKSUM_CALCULATION, AWS_RESPONSE_CHECKSUM_VALIDATION

volume config-volume (projected) → /deployments/config
  ├ configMap polaris / application.properties
  └ secret polaris-token-broker / symmetric.key      ← 토큰 서명 키는 env가 아니라 파일로 마운트
```

- S3와 DB 자격 증명은 **환경 변수**로 들어간다. 환경 변수 이름이 곧 Quarkus 설정 키(`quarkus.datasource.*`)다.
- 토큰 서명 키는 **파일**로 마운트된다. ConfigMap과 Secret을 projected volume 하나로 합쳐 `/deployments/config` 아래에 둔다.

차트가 만든 ConfigMap `polaris`의 `application.properties`에서 이번 편과 관련된 줄만 추렸다(비밀 값은 없다).

```properties
polaris.persistence.type=relational-jdbc
quarkus.datasource.jdbc.additional-jdbc-properties.currentSchema=POLARIS_SCHEMA   # ← 8편의 polaris_schema
polaris.realm-context.realms=POLARIS
polaris.authentication.type=internal
polaris.authentication.token-broker.type=symmetric-key
polaris.authentication.token-broker.symmetric-key.file=/deployments/config/symmetric.key
polaris.authentication.token-broker.max-token-generation=PT1H                       # 토큰 수명 1시간
quarkus.http.port=8181
quarkus.management.port=8182
```

- `currentSchema=POLARIS_SCHEMA` — [8편 1-2](/posts/Lakehouse-Lab-08-CNPG-Polaris-DB-Cluster/)에서 `postInitApplicationSQL`로 미리 만든 `polaris_schema`가 바로 이것이다. 따옴표가 없으니 PostgreSQL에서는 소문자가 된다.
- `symmetric-key.file` — 위 projected volume의 파일 경로와 정확히 같다.
- `authentication.type=internal` — 외부 IdP 없이 Polaris가 직접 토큰을 발급한다(2-2의 토큰 브로커).

### 4-5. 배포와 기동 확인

```bash
git add apps/polaris.yaml values/polaris.yaml
git commit -m "feat: lab5 polaris 서버 추가 apps + values" && git push
argocd app get root --refresh >/dev/null && argocd app wait polaris --health --timeout 600
kubectl -n polaris logs deploy/polaris | grep started
```

```
INFO [io.quarkus] polaris-server 1.8.0 on JVM (powered by Quarkus 3.39.3) started in 1.865s.
     Listening on: http://0.0.0.0:8181. Management interface listening on http://0.0.0.0:8182.
```

포트가 **두 개** 열렸다.

```bash
kubectl -n polaris get svc polaris polaris-mgmt
```

```
NAME           TYPE        CLUSTER-IP     PORT(S)
polaris        ClusterIP   10.96.58.121   8181/TCP   ← REST API (카탈로그, OAuth 토큰)
polaris-mgmt   ClusterIP   None           8182/TCP   ← 관리 포트 (headless)
```

```
(Deployment의 프로브)
liveness  GET /q/health/live   port polaris-mgmt(8182)
readiness GET /q/health/ready  port polaris-mgmt(8182)
```

### 4-6. API 포트와 관리 포트를 나누는 이유

Polaris는 Java 프레임워크 **Quarkus**로 만든 서버다. Quarkus는 health(`/q/health`)와 metrics(`/q/metrics`)를 별도의 **management interface** 포트로 내보낼 수 있다.

```mermaid
flowchart LR
    subgraph POD["Polaris Pod"]
      API["8181<br>REST API"]
      MG["8182<br>management<br>/q/health · /q/metrics"]
    end
    E["Spark · Trino<br>polaris-setup.sh"] -->|"Service polaris"| API
    KL["kubelet<br>liveness · readiness"] --> MG
    PR["Prometheus<br>(Lab 9)"] -->|"Service polaris-mgmt"| MG

    style API fill:#5A45FF,color:#fff
    style MG fill:#1a3a4a,color:#fff
```

| 포트 | 쓰는 쪽 | Service |
|---|---|---|
| 8181 | 엔진, 관리 스크립트 | `polaris` (ClusterIP) |
| 8182 | kubelet 프로브, Prometheus | `polaris-mgmt` (headless) |

이렇게 나눠 두면 **클라이언트용 트래픽과 운영용 트래픽을 따로 다룰 수 있다.** 예를 들어 Ingress나 NetworkPolicy로 API만 외부에 열고 health·metrics는 클러스터 안에만 둘 수 있다.

---

## 5. 메타스토어 부트스트랩

서버는 떴다. 하지만 메타스토어에 **realm과 root 계정이 없으면** 토큰도 받을 수 없고 카탈로그도 만들 수 없다. 비어 있는 DB에 테이블을 만들고 realm과 root 계정을 넣는 것이 부트스트랩이다.

### 5-1. Job — `jobs/polaris-bootstrap.yaml`

가이드와 같은 내용이다.

```yaml
# jobs/polaris-bootstrap.yaml
# Polaris 메타스토어 부트스트랩 (최초 1회만 실행)
# 스키마 테이블 생성 + realm POLARIS + root 계정 생성
apiVersion: batch/v1
kind: Job
metadata:
  name: polaris-bootstrap
  namespace: polaris
spec:
  backoffLimit: 0                 # 실패해도 재시도하지 않는다 (같은 부트스트랩을 반복할 이유가 없음)
  ttlSecondsAfterFinished: 3600   # 끝나고 1시간 뒤 Job 자동 정리
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: admin-tool
          image: apache/polaris-admin-tool:1.8.0
          args:
            - bootstrap
            - -r
            - POLARIS                              # 만들 realm
            - -c
            - POLARIS,root,$(POLARIS_ROOT_SECRET)  # realm,client_id,client_secret
          env:
            - name: POLARIS_PERSISTENCE_TYPE
              value: relational-jdbc
            - name: QUARKUS_DATASOURCE_USERNAME
              valueFrom: {secretKeyRef: {name: polaris-db-app, key: username}}
            - name: QUARKUS_DATASOURCE_PASSWORD
              valueFrom: {secretKeyRef: {name: polaris-db-app, key: password}}
            - name: QUARKUS_DATASOURCE_JDBC_URL
              valueFrom: {secretKeyRef: {name: polaris-db-app, key: jdbc-uri}}
            - name: POLARIS_ROOT_SECRET
              valueFrom: {secretKeyRef: {name: polaris-root, key: root-secret}}
```

- admin tool은 서버와 **같은 메타스토어**(`polaris-db-app`)에 직접 붙는다. 서버 API를 거치지 않는다.
- `-c POLARIS,root,<secret>`은 `POLARIS` realm에 client_id `root`, client_secret `<secret>`인 root 계정을 만든다.
- `backoffLimit: 0`, `restartPolicy: Never` — 실패하면 그대로 멈춘다. 같은 부트스트랩을 반복할 이유가 없다.
- `ttlSecondsAfterFinished: 3600` — 끝나고 1시간 뒤 Job이 자동으로 정리된다. 그래서 **로그를 보려면 1시간 안에** 봐야 한다(나는 놓쳤다. 6장 검증 상태 참고).

### 5-2. 🔦 `$(POLARIS_ROOT_SECRET)` — 셸이 아니라 Kubernetes가 치환한다

`args`의 `$(POLARIS_ROOT_SECRET)`은 셸 문법처럼 보이지만 **Kubernetes의 변수 치환**이다. 컨테이너의 `env`에 정의된 변수를 `command`·`args`에서 `$(이름)`으로 참조할 수 있다.

```
env: POLARIS_ROOT_SECRET ← secretKeyRef polaris-root / root-secret
                    │
                    ▼  (kubelet이 컨테이너를 시작할 때 치환)
args: -c POLARIS,root,$(POLARIS_ROOT_SECRET)
                    │
                    ▼
실제 실행: bootstrap -r POLARIS -c POLARIS,root,<실제 비밀번호>
```

덕분에 **root 비밀번호가 YAML에 들어가지 않는다.** 셸을 거치지 않으므로 `sh -c`로 감쌀 필요도 없다. 참고로 `$(이름)`의 변수가 env에 정의돼 있지 않으면 치환되지 않고 **문자 그대로** 남는다.

root 비밀번호의 원본은 `create-secrets.sh`가 만든 `POLARIS_ROOT_SECRET`이다. 다음 편의 `polaris-setup.sh`도 **같은 값**으로 root 토큰을 받는다.

### 5-3. 실행

```bash
kubectl apply -f jobs/polaris-bootstrap.yaml
kubectl -n polaris wait job/polaris-bootstrap --for=condition=complete --timeout=300s
kubectl -n polaris logs job/polaris-bootstrap
```

11:24에 실행해 Job이 complete됐다. 파일은 그 뒤에 커밋했다(`92cc68c`). Argo CD는 `jobs/`를 보지 않으므로 커밋 시점은 배포와 상관없다.

### 5-4. 🔦 왜 Argo CD(Helm hook)에 넣지 않았나

[7편 4장](/posts/Lakehouse-Lab-07-GitOps-Repo-Layout-and-Operators/)에서 "`jobs/`는 Argo CD 밖에 있다"고 정리했는데, 그 대표 사례가 이 Job이다.

```mermaid
flowchart TB
    subgraph HOOK["❌ Argo CD hook (PostSync)에 넣으면"]
      direction LR
      H1["동기화"] --> H2["부트스트랩 실행"]
      H2 --> H3["다시 동기화"] --> H4["또 실행 →<br>'이미 부트스트랩됨' 실패"]
      H4 --> H5["실패한 Job이 계속 쌓임"]
    end
    subgraph SPLIT["✅ 나눈 구조"]
      direction LR
      G["GitOps (Argo CD)<br>계속 맞춰야 하는 상태<br>= 서버 Deployment"]
      J["kubectl Job<br>한 번 하고 끝나는 절차<br>= 메타스토어 초기화"]
    end

    style HOOK fill:#4a1a1a,color:#fff
    style SPLIT fill:#0a3a1a,color:#fff
```

- 부트스트랩은 realm당 **딱 한 번만 성공**하는 작업이다.
- hook으로 넣으면 재동기화할 때마다 다시 실행되고, "이미 부트스트랩됨"으로 실패한 Job이 남는다(가이드 31쪽 시나리오 B 설명).
- 그래서 **선언적으로 계속 맞춰야 하는 상태**(서버)는 GitOps로, **한 번 하고 끝나는 절차**(DB 초기화)는 kubectl Job으로 나눴다.

8편의 `postInitApplicationSQL`이 "클러스터를 처음 만들 때 한 번만" 실행되는 것과 같은 성격이다. 다만 그건 CNPG가 "처음인지"를 판단해 주고, 이번엔 **사람이 판단해서** 한 번 실행한다.

### 5-5. DB에 생긴 것

8편 5장과 같은 방법으로 primary에 붙어 확인했다.

```bash
PRIMARY=$(kubectl -n polaris get cluster polaris-db -o jsonpath='{.status.currentPrimary}')
kubectl -n polaris exec -it $PRIMARY -c postgres -- psql -d polaris -c '\dt polaris_schema.*'
```

```
                          List of tables
     Schema     |             Name              | Type  |  Owner
----------------+-------------------------------+-------+---------
 polaris_schema | commit_metrics_report         | table | polaris
 polaris_schema | entities                      | table | polaris
 polaris_schema | events                        | table | polaris
 polaris_schema | grant_records                 | table | polaris
 polaris_schema | policy_mapping_record         | table | polaris
 polaris_schema | principal_authentication_data | table | polaris
 polaris_schema | scan_metrics_report           | table | polaris
 polaris_schema | version                       | table | polaris
(8 rows)
```

8편에서 비어 있던 `polaris_schema`에 **테이블 8개**가 생겼다. 소유자가 `polaris`인 것도 8편의 `AUTHORIZATION polaris` 덕분이다.

```bash
kubectl -n polaris exec -it $PRIMARY -c postgres -- psql -d polaris -c 'select * from polaris_schema.version'
```

```
 version_key | version_value
-------------+---------------
 version     |             6           ← 메타스토어 스키마 버전
```

`entities` 테이블에서 부트스트랩 직후에 생긴 행의 이름과 생성 시각(KST)을 보면 이렇다.

```
root_container | 2026-11-24 11:24:51
root           | 2026-11-24 11:24:51
service_admin  | 2026-11-24 11:24:51
```

| 엔티티 | 의미 |
|---|---|
| `root_container` | realm의 뿌리 엔티티 |
| `root` | root principal (Job의 `-c POLARIS,root,...`) |
| `service_admin` | root에 붙는 기본 principal role |

세 개가 **같은 초**에 생겼다. Job 한 번에 만들어진 것이다.

| 테이블 | 들어가는 것 |
|---|---|
| `entities` | 카탈로그, principal, role 등 **Polaris의 모든 "객체"**. type_code로 종류를 구분한다 |
| `grant_records` | 권한 연결 (누가 무엇에 어떤 권한) |
| `principal_authentication_data` | 비밀번호 해시 같은 인증 정보 |
| `version` | 메타스토어 스키마 버전 |

다음 편에서 카탈로그와 계정을 만든 뒤 이 테이블들을 다시 열어 볼 예정이다.

### 5-6. 이번 편에서 추가된 파일

```
practice/
├── apps/polaris.yaml            # 추가 (Helm 차트형, multi-source)
├── values/polaris.yaml          # 추가
└── jobs/polaris-bootstrap.yaml  # 추가 (Argo CD 밖, kubectl로 1회 실행)
```

---

## 6. 가이드와 다른 점 — `AWS_REGION`

가이드는 `AWS_REGION: us-east-1`인데, 내 values에는 **`ap-northeast-2`** 가 들어갔다.

| 위치 | 리전 |
|---|---|
| 가이드 `values/polaris.yaml` | `us-east-1` |
| **내 `values/polaris.yaml`** | **`ap-northeast-2`** |
| `create-secrets.sh`의 `lakehouse-s3` Secret (Spark·Trino용, 3편 6-2) | `us-east-1` |
| 다음 편 `polaris-setup.sh`가 만들 카탈로그 설정 | `us-east-1` |

같은 저장소 안에 리전 값이 섞여 있는 상태다.

- SeaweedFS 같은 S3 호환 스토리지는 보통 리전을 크게 따지지 않는다.
- 다만 요청 서명(SigV4)에 리전이 들어가므로, 엔진과 서버가 다른 리전을 쓰는 것이 문제가 될 수 있는지는 확인이 필요하다.
- 지금 Polaris는 Healthy다. 하지만 **Polaris가 아직 S3에 파일을 한 번도 쓰지 않았다.** 테이블은 Lab 6에서 처음 생긴다. 그래서 영향이 있는지는 🤔 아직 모른다. Lab 6에서 확인하고, 문제가 되면 `us-east-1`로 맞출 생각이다.

---

## 7. 확인하지 못한 것

> **⚠️ 이 장은 예상이다. 직접 확인하지 않았다.**

- **replica를 늘려도 괜찮은가.** Polaris Pod는 차트 기본값대로 1개다. 토큰 서명 키를 Secret으로 고정했으니(2-3) replica를 늘려도 토큰 검증은 맞을 것으로 예상한다. 직접 늘려 보지는 않았다.
- **앱 동기화 순서.** 3-4의 `cnpg-operator` → `polaris-db` 순서 문제는 이번에 재현되지 않았다.
- **`AWS_REGION` 차이의 영향.** 6장.

---

## 📝 이번 편 요약

```
카탈로그 개념
├─ Iceberg 테이블 = S3 위의 파일 묶음 (Parquet · manifest · metadata.json)
├─ 🔦 카탈로그 = "테이블 → 최신 metadata.json" 포인터를 compare-and-swap으로 바꾸는 곳
└─ 엔진은 Polaris에 위치·권한만 묻고, Parquet은 S3와 직접 → Polaris에 필요한 건 DB + S3 키

Polaris
├─ Iceberg REST Catalog spec 구현 + RBAC + 관리 API
├─ realm(테넌트) POLARIS 하나 · 메타스토어 relational-jdbc
└─ 토큰 브로커: 서명 키를 Secret으로 고정 (재시작·확장해도 토큰 유효)

복구 (새 맥북)
└─ Argo CD는 GitHub을 본다 → kubectl apply -f bootstrap/root.yaml 한 줄로 Lab 4까지 복구
     옮길 것: 저장소 + ~/.lakehouse-lab.env

서버
├─ multi-source Helm 앱, 히스토리에 리비전 2개 (차트 1.8.0 + Git 6b868ee)
├─ 🔦 values엔 Secret 이름 + 키 이름만 → env(secretKeyRef) / 파일(projected volume)로 연결
└─ 8181 API / 8182 관리(health · metrics) 포트 분리

부트스트랩
├─ admin tool Job: 테이블 생성 + realm + root 계정
├─ 🔦 $(VAR) = Kubernetes 변수 치환 → 비밀번호가 YAML에 없음
├─ Argo CD hook에 넣지 않음: 한 번만 성공하는 작업은 GitOps 밖
└─ 결과: 테이블 8개 · version 6 · root_container / root / service_admin
```

| 개념 | 한 줄 정의 |
|---|---|
| **데이터 카탈로그** (Iceberg) | 테이블 이름 → 최신 `metadata.json` 위치를 원자적으로 기록하고 바꾸는 곳 |
| **`metadata.json`** | Iceberg 테이블의 스키마·파티션·스냅샷 목록을 담은 파일. 쓸 때마다 새로 생긴다 |
| **compare-and-swap** | "현재 값이 내가 본 값일 때만 바꿔라"는 원자적 갱신. 동시 커밋 중 한쪽만 성공시킨다 |
| **Iceberg REST Catalog spec** | 카탈로그와 엔진 사이의 표준 HTTP API 규격 |
| **Apache Polaris** | REST Catalog spec을 구현하고 RBAC·관리 API를 더한 카탈로그 서버 |
| **Realm** | Polaris의 최상위 격리 단위(테넌트). `Polaris-Realm` 헤더로 고른다 |
| **메타스토어** (persistence) | Polaris 자신의 상태를 저장하는 DB |
| **토큰 브로커** | OAuth2 `client_credentials`로 JWT를 발급하고 검증하는 Polaris 내부 기능 |
| **부트스트랩** | 메타스토어에 테이블·realm·root 계정을 만드는 최초 1회 작업 |
| **`$(VAR)` 치환** | 컨테이너 env 변수를 `command`·`args`에서 참조하는 Kubernetes 기능 |
| **management interface** | Quarkus가 health·metrics를 API와 다른 포트로 내보내는 기능 |
| **projected volume** | ConfigMap·Secret 등 여러 소스를 한 디렉터리에 합쳐 마운트하는 볼륨 |

---

## 💭 느낀 점

**1. 카탈로그를 "포인터 하나"로 이해하니 필요한 것이 정리됐다.**

처음엔 Polaris가 데이터를 들고 있는 줄 알았다. "테이블 이름 → 최신 `metadata.json` 위치를 원자적으로 바꿔 주는 곳"이라고 이해하고 나니, Polaris에 왜 DB와 S3 키가 **둘 다** 필요한지가 바로 정리됐다. 포인터는 DB에, 그 포인터가 가리키는 파일은 S3에 있다.

**2. values에 비밀 값이 하나도 없다.**

CNPG가 만든 Secret과 스크립트가 만든 Secret을 차트가 **키 이름으로만** 엮는다. 저장소를 public으로 둬도 되는 이유가 습관이 아니라 **구조**에 있다. `access-key`가 값인 줄 알고 한참 헤맸는데, 그게 "키 이름"이라는 걸 알고 나니 3편과 8편의 Secret이 한 줄로 이어졌다.

**3. 컴퓨터를 바꿨는데 `kubectl apply` 한 줄로 DB까지 돌아왔다.**

GitOps를 처음 체감한 순간이었다. Argo CD가 텅 비어 있을 때는 잠깐 당황했지만, 원인이 "아무것도 apply하지 않았다"였다는 게 오히려 GitOps의 구조를 잘 보여 준다. 클러스터의 상태는 Git에 있고, 클러스터에는 **어디를 볼지**만 알려 주면 된다.

---

## 🔗 다음 편 예고

Lab 5 후반부다. `polaris-setup.sh`로 카탈로그 `lakehouse`와 권한 4단계(principal → principal role → catalog role → privilege)를 만든다. spark(쓰기)·trino(읽기) 서비스 계정을 발급해 Kubernetes Secret으로 넘기고, REST API로 결과를 확인한다. 이번 편에서 본 `entities`·`grant_records` 테이블도 다시 열어 보고, 가이드의 8182 포트포워딩 오타도 다룰 예정이다.

---

## 📚 참고

- [Apache Polaris](https://polaris.apache.org/)
- [Apache Iceberg — REST Catalog spec](https://iceberg.apache.org/rest-catalog-spec/)
- [Apache Iceberg — Table Spec (metadata.json, snapshot, manifest)](https://iceberg.apache.org/spec/)
- [Argo CD — Multiple Sources for an Application (`ref`, `$values`)](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/)
- [Argo CD — Cluster Bootstrapping (App of Apps)](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)
- [Kubernetes — Define Dependent Environment Variables (`$(VAR)`)](https://kubernetes.io/docs/tasks/inject-data-application/define-interdependent-environment-variables/)
- [Quarkus — Management interface reference](https://quarkus.io/guides/management-interface-reference)

> 3장의 `No resources found`와 root 앱 apply 후의 복구, 4장의 Application·values, 배포 히스토리(리비전 `1.8.0` + `6b868ee`), 서버 기동 로그, Service 2개와 프로브 포트, Deployment의 env·projected volume 구성, ConfigMap 내용, 5장의 테이블 8개·version 6·엔티티 3개와 생성 시각은 직접 확인한 결과다. 3-3의 앱 목록은 polaris를 켜기 전 상태를 재구성한 것이다. Deployment 구조, ConfigMap, 테이블 목록, 엔티티 생성 시각은 실습 뒤 같은 클러스터를 다시 조회해 모은 것으로, 실습 당시와 상태는 같다. 부트스트랩 Job 로그는 `ttlSecondsAfterFinished`로 정리돼 원문을 남기지 못했다. 부트스트랩을 Argo CD hook에 넣지 않은 이유는 가이드 설명 기준이다. `AWS_REGION` 차이의 영향, replica 확장 시 토큰 검증, 앱 동기화 순서 문제는 확인하지 않았다. 1장의 테이블·파일 이름은 설명용 예시다. Secret 값은 글에 넣지 않았고, 저장소 주소의 GitHub ID는 `<GITHUB_ID>`로 바꿨다.
