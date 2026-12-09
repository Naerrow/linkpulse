# linkpulse

**Fast URL shortener with real-time click analytics.**
Built and operated as a production service, with a focus on reliability and observability.

링크를 짧게 만들고, 그 링크가 *실제로 어떻게 쓰이는지* — 클릭 수, 유입 경로, 시간대 — 를 바로 볼 수 있는 가볍고 빠른 서비스입니다.

## 왜 만들었나

기존 URL 단축 서비스는 분석이 빈약하거나 무겁다고 느꼈습니다. linkpulse는 단축이라는 단순한 기능에 더해 *링크의 실제 사용 흐름*을 가볍게 보여주는 데 집중합니다.
그리고 기능보다 중요하게 둔 목표는 따로 있습니다 — **작은 서비스라도 끝까지 직접, 안정적으로 운영하는 것.** 그래서 자동 배포·모니터링·장애 대응 체계를 갖추고 실제 트래픽을 받으며 운영합니다.

## 주요 기능

- 긴 URL → 짧은 키 발급, 짧은 키 → 원본 리다이렉트(302 — 매 방문을 서버가 받아야 집계가 맞다)
- 링크별 클릭 수 집계와 조회(`GET /api/links/{code}`)
- **링크 생성은 운영자만** 한다. 방문자는 화면에서 **링크를 요청**하고, 운영자가 주소를 직접 보고 승인하면
  요청 때 받은 확인 링크로 결과를 본다. 개인정보는 받지 않는다([plan 0011](docs/plans/0011-owner-ui-and-link-requests/plan.md))
- 화면 한 장(`/`) — Go 바이너리에 내장돼 인프라·비용이 늘지 않는다
- IP별 레이트리밋(쓰기·통계·읽기 3단계)

> 아직 없는 것: 유입 경로(referrer)·시간대 분석, Redis 캐시·분산 레이트리밋 — P5 이후.

## 아키텍처 (클라우드)

사용자 → Route53 → ALB(HTTPS, ACM) → EKS 파드(app, HPA 2~6개) → RDS(PostgreSQL)
클릭은 리다이렉트와 분리돼 SQS로 모아 반영합니다. 모든 AWS 리소스는 Terraform으로 관리(IaC)되며, VPC의 퍼블릭/프라이빗 서브넷으로 분리되어 있습니다.

- IaC: Terraform · 클라우드: AWS(ap-northeast-2)
- 런타임: EKS(관리형 노드 t4g.medium 3대) · 인그레스: 기존 ALB + TargetGroupBinding(AWS Load Balancer Controller)
- 데이터: RDS PostgreSQL(마스터 비밀번호는 Secrets Manager가 7일마다 자동 회전) · 큐: SQS
- CI/CD: GitHub Actions(빌드·테스트·GHCR 푸시) → ArgoCD + Image Updater(GitOps 배포) · 차트: Helm(`deploy/helm/linkpulse`)
- 관측성: CloudWatch(구조화 로깅·지표·알람, 로그는 Fluent Bit) · 클러스터 안 Prometheus·Grafana(앱 지표, SLO 소진 알림 → Slack, [ADR 0008](docs/adr/0008-in-cluster-prometheus.md)) · 요청 로그는 오류·느린 요청 전부 + 나머지 1/100 표본([ADR 0009](docs/adr/0009-runtime-defaults-and-log-sampling.md))

**AWS 운영 단계(P5)**에서는 클릭 집계를 비동기로 전환하고 EKS에서 확장, 관측, 인프라 재구축을 검증했습니다. **하이브리드 단계(P6)**에서는 같은 이미지와 Helm 차트를 쓰는 홈랩 k3s 배포 기반을 마련했습니다. 홈랩 실환경 검증과 AWS 연동은 후속 단계입니다. [AWS 재측정](load/k6/results/0015-observability.md) · [홈랩 설계](docs/adr/0010-home-site.md)

## 운영 (operations)

- 자동 배포: `main` 머지 시 GitHub Actions가 빌드·테스트 후 GHCR에 이미지(arm64+amd64)를 올리고, 클러스터 안의 Image Updater·ArgoCD가 롤링 배포한다(CI에 AWS 권한 없음). 롤백은 ArgoCD에서 이미지를 고정한다([ADR 0007](docs/adr/0007-ecs-to-eks.md))
- 탐지: CloudWatch 알람(ALB 5xx·지연·RDS·클릭 큐) + 외부 카나리(Route53 헬스체크가 `/readyz`를 30초마다 호출) → Slack·SMS
- **비밀번호 회전 자동 복구**: DB 인증 실패가 발생하면 앱이 런타임에 새 비밀번호를 조회해 연결을 다시 맺는다. [ADR 0006](docs/adr/0006-runtime-db-credentials.md)
- 백업과 복원 절차는 RDS 자동 백업과 시점 복원 런북으로 관리한다. [ADR 0005](docs/adr/0005-backup-restore-dr.md) · [복원 런북](docs/runbooks/rds-restore.md)
- 장애 대응: 알람별 런북([`alarm-response.md`](docs/runbooks/alarm-response.md)), 실제 장애·GameDay 회고([`docs/postmortems/`](docs/postmortems/))
- 부하: k6로 한도 안 p95 10ms, 한도 밖 429 보호, 클릭 집계 유실 0 확인([`load/k6/`](load/k6/))

### 운영 검증 결과

부하 수치는 서울 리전에서 수행한 단계별 k6 시험 결과입니다. p95는 ALB가 측정한 타깃 응답 시간입니다.

| 항목 | 변경 및 검증 결과 | 근거 |
| --- | --- | --- |
| 클릭 집계 | 인기 링크 한 행의 동기 갱신을 SQS 배치 처리로 분리했다. 같은 **800 RPS**에서 p95가 **118.6 → 2.6ms**로 줄었다. | [기준선](load/k6/results/0012-baseline.md) · [SQS 적용 후 재측정](load/k6/results/0013-async-clicks.md) |
| EKS 확장 | HPA가 **2 → 4 → 6파드**로 확장됐다. 인기 링크 **6,400 RPS 목표 단계**에서 ALB 처리량 **6,351.1 RPS**, p95 **61.1ms**, 서버 5xx **0건**을 기록했다. | [HPA 측정](load/k6/results/0014-eks.md) · [최종 재측정](load/k6/results/0015-observability.md) |
| 로그 수집 | 정상 요청 로그를 **1/100** 표본화하고 100ms 이상 응답과 4xx·5xx는 모두 보존했다. **3,200 RPS** 분산 부하에서 로그량은 **138 → 1.7MB/분**, Fluent Bit CPU 합은 **369.5 → 15.6mCPU**로 줄었다. | [로그 표본화 실측](load/k6/results/0016-followups.md) |
| DB 자격증명 회전 | 인증 실패 시 앱이 새 자격증명을 다시 읽도록 했다. 연결 수명을 30초로 설정한 ECS 회전 드릴에서 `/readyz` 503 발생 **약 61초** 뒤 사람 개입 없이 회복했다. | [회전 장애 종결 회고](docs/postmortems/2026-10-07-rotation-resolved-retro.md) |
| 무트래픽 장애 탐지 | 전면 다운 드릴에서 `HealthyHostCount`의 **7분 공백**을 확인했다. Route 53 카나리를 적용한 드릴에서는 장애 시작 후 **3분 44초**에 ALB 5xx 알람, **5분 47초**에 카나리 전용 알람이 발화했다. | [무트래픽 장애 드릴](docs/adr/0004-notraffic-canary.md) |

## 로컬 실행

전체 스택(app + Postgres)을 docker-compose로 띄웁니다.

```bash
docker compose up --build
```

브라우저에서 <http://localhost:8080>을 열면 방문자 화면(링크 요청)이 뜹니다.
운영자 화면은 **<http://localhost:8080/#admin>**이고(방문자에게는 링크가 없다), 로컬 운영자 토큰은 **`dev-token`**입니다
(`docker-compose.yml`에는 그 해시만 들어 있고, 운영 토큰과는 무관합니다).

```bash
# 단축 생성(관리자) → {"code":"...","short_url":"http://localhost:8080/...", ...}
curl -X POST localhost:8080/api/links -H 'Authorization: Bearer dev-token' -d '{"url":"https://example.com"}'
# 리다이렉트 (위 응답의 code 사용)
curl -i localhost:8080/<code>
# 방문자 링크 요청 → {"id":"...","status":"pending","status_url":"http://localhost:8080/#r=...", ...}
curl -X POST localhost:8080/api/requests -d '{"url":"https://example.com/wanted","note":"메모"}'
```

| API | 누가 | 내용 |
| --- | --- | --- |
| `POST /api/links` | 관리자 | 직접 생성 |
| `GET /{code}` · `GET /api/links/{code}` | 누구나 | 리다이렉트 · 클릭 수 |
| `POST /api/requests` · `GET /api/requests/{id}` | 누구나 | 링크 요청 · 결과 확인 |
| `GET /api/admin/requests` | 관리자 | 대기 목록 |
| `POST /api/admin/requests/{id}/approve` · `/reject` | 관리자 | 승인(링크 발급) · 거절 |
| `GET /api/admin/links` · `POST /api/admin/links/{code}/disable` · `/enable` | 관리자 | 최근 링크 · 중단(410) · 다시 사용 |

관리자 인증은 `Authorization: Bearer <토큰>`입니다. 서버에는 토큰의 SHA-256 해시만 `ADMIN_TOKEN_SHA256`으로 주고, 비어 있으면 관리자 기능이 꺼집니다.

- 데이터는 Postgres에 저장되며 `pgdata` 볼륨으로 재시작 후에도 유지됩니다.
- 종료: `docker compose down` (데이터까지 지우려면 `docker compose down -v`).
- 호스트 8080이 이미 쓰이면: `APP_HOST_PORT=8088 docker compose up --build` (단축 URL도 그 포트로 맞춰집니다).

DB 없이 앱만 빠르게 띄우려면(인메모리, 재시작 시 데이터 소실):

```bash
cd app && ADMIN_TOKEN_SHA256=c91cbbedf8c712e8e2b7517ddeca8fe4fde839ebd8339e0b2001363002b37712 go run ./cmd/server
```

`ADMIN_TOKEN_SHA256`은 `dev-token`의 해시입니다. 빼고 띄우면 관리자 기능이 꺼집니다.

## 저장소 구조

```
/app    애플리케이션 + 테스트
/infra  Terraform (prod: VPC, EKS, ALB, RDS, SQS, IAM, 알람·카나리 / k8s: 클러스터 안 컨트롤러·사이트 값)
/deploy  Helm 차트(사이트를 모르는 앱 차트)
/.github/workflows  CI/CD
/docs   ADR · 계획(plans) · 런북 · 장애 회고
/load   k6 부하 테스트 · GameDay 장애 주입 이미지
/scripts  prod 전체 재기동·삭제 스크립트, 차트 검사
```

## 인프라 배포 (Terraform)

AWS(ap-northeast-2) EKS 배포의 상세 런북은 [`infra/README.md`](infra/README.md)에 있습니다. 요약:

- `infra/bootstrap` → state용 S3 버킷, `infra/prod` → AWS 리소스(VPC·ALB·EKS·RDS·SQS·IAM), `infra/k8s` → 클러스터 안(kube-prometheus-stack·LB 컨트롤러·ArgoCD·Fluent Bit·사이트 값).
- 집 사이트(P6): `infra/home`(Proxmox VM)·`infra/home/ansible`(k3s·PostgreSQL)·`infra/home-aws`(Roles Anywhere·집 큐)·`infra/home-k8s` — 같은 이미지·같은 차트에 `values-home.yaml`([`home-site.md`](docs/runbooks/home-site.md), [ADR 0010](docs/adr/0010-home-site.md)).
- **모든 `apply`는 사람이 직접**, **Terraform 1.10+** 필요(S3 네이티브 lockfile, DynamoDB 미사용).
- 순서: bootstrap apply → prod apply → k8s apply → ArgoCD가 앱을 동기화. 켜고 끄기는 `scripts/full-apply-prod.sh`·`full-destroy-prod.sh`.
- **이미지는 CI가 GHCR에 올리고 배포는 ArgoCD가**, `terraform apply`는 인프라만 담당합니다(경계: [ADR 0007](docs/adr/0007-ecs-to-eks.md)).

## 라이선스

MIT (예정)
