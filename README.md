# 🚦 Spring Boot Traffic Lab

**대용량 트래픽 시나리오 9개를 Java 21 · Spring Boot 4로 직접 구현하고, 제한된 자원에서 측정하며 개선하는 실습 저장소**

**Summary** — A hands-on lab that rebuilds nine high-traffic backend scenarios (board search, waiting queue, first-come coupons, lowest-price ranking, flash sale, serverless shop, feature flags, data migration and a Kubernetes SNS) with Java 21 and Spring Boot 4.
Every project starts from a simple baseline, finds the bottleneck with k6 load tests under fixed resource limits, and records each improvement as a numbered measurement.
Built with Spring Data JPA, MySQL, PostgreSQL, Redis, Kafka (KRaft), Testcontainers, Prometheus and Grafana.

---

## About this repository

실무에서 초당 수천 건의 트래픽을 직접 다룰 기회가 많지 않아, 대용량 트래픽 강의의 9개 프로젝트를 요구사항부터 다시 읽고 최신 스택으로 직접 설계·구현합니다. 프로젝트마다 단순한 구현으로 기준선을 먼저 재고, 병목을 찾아 한 번에 하나씩 바꾸며 다시 잽니다.

모든 측정은 앱 컨테이너를 2 CPU · 2GB로 제한한 같은 조건에서 하며, 측정 절차와 판정 기준은 [측정 규칙](./docs/measurement.md)에 모았습니다. 강의 코드는 구조와 흐름만 참고하고, 이 저장소의 코드는 직접 작성합니다.

### 프로젝트 목록

프로젝트 폴더는 그 프로젝트를 시작할 때 만듭니다.

| 프로젝트 | 설명 | 상태 |
|---|---|---|
| p1-board | 게시판: 게시글 100만 건 위에서 검색을 캐시·인덱스로 가속 | 예정 |
| p2-queue | 대기열: 접속이 몰릴 때 순번을 발급하고 입장을 제어 | 예정 |
| p3-coupon | 선착순 쿠폰: 한정 수량 쿠폰을 초과 발급 없이 처리 | 예정 |
| p4-lowest-price | 최저가: 상품별 최저가 순위를 실시간으로 갱신·조회 | 예정 |
| p5-black-friday | 블랙프라이데이: 짧은 시간에 몰리는 주문을 재고 정합성을 지키며 처리 | 예정 |
| p6-serverless | 서버리스 쇼핑몰: Spring Boot를 AWS Lambda 위에서 운영 | 예정 |
| p7-feature-flag | 피처 플래그: 플래그 조회를 초저지연으로 제공 | 예정 |
| p8-migration | 광고 데이터 마이그레이션: 대량 데이터를 서비스 중단 없이 새 DB로 이전 | 예정 |
| p9-k8s-sns | 쿠버네티스 SNS: 타임라인 서비스를 쿠버네티스에서 운영 | 예정 |

## Built With

| 분류 | 기술 |
|---|---|
| Language · Framework | Java 21 (Temurin), Spring Boot 4.x, Gradle Kotlin DSL |
| Database · Cache | MySQL 8.4, PostgreSQL 17, Redis 8 |
| Messaging | Kafka 4.x (KRaft) |
| Observability · Test | Prometheus, Grafana, k6 1.5, Testcontainers |
| Infra | Docker Compose (Docker Desktop) |

프로젝트별로 더 쓰는 기술(Cassandra, flagd, RabbitMQ, kind, AWS 등)은 각 프로젝트 README에 적습니다.

## Getting started

### Prerequisites

| 도구 | 버전 | 비고 |
|---|---|---|
| JDK | 21 | Temurin 권장. 기본 JDK가 다르면 각 프로젝트의 Gradle toolchain이 21로 고정합니다 |
| Docker Desktop | 27.x 이상 | 공통 인프라 실행. 리소스 제한을 걸 수 있도록 메모리 24GB 이상 할당 |
| k6 | 1.x | 부하 테스트. 호스트에서 실행합니다 |

### Installation

1. **저장소 클론**

```bash
git clone https://github.com/heizence/spring-boot-traffic-lab.git
cd spring-boot-traffic-lab
```

2. **공통 인프라 실행**

```bash
cd infra
docker compose up -d
```

MySQL, PostgreSQL, Redis, Kafka, Prometheus, Grafana가 리소스 제한을 건 상태로 뜹니다. 구성과 포트는 [infra/README.md](./infra/README.md)에 있습니다.

3. **프로젝트 실행**

각 프로젝트의 실행 방법과 부하 테스트 방법은 프로젝트 README를 참고하세요.

<details>
<summary>공통 인프라 포트 목록 (클릭)</summary>

로컬에 기본 포트로 떠 있는 PostgreSQL·Redis와 충돌하지 않도록, 컨테이너 포트에 10000을 더한 호스트 포트를 씁니다.

| 구성 요소 | 호스트 포트 |
|---|---|
| MySQL | 13306 |
| PostgreSQL | 15432 |
| Redis | 16379 |
| Kafka | 19092 |
| Prometheus | 19090 |
| Grafana | 13000 |

</details>

## 저장소 구조

```text
spring-boot-traffic-lab/
├── docs/
│   ├── doc-standard.md   # 문서 규격: README와 docs 작성 규칙
│   └── measurement.md    # 측정 규칙: 환경, 리소스 제한, 절차, 판정 기준
├── infra/                # 공통 인프라(Docker Compose, Prometheus, Grafana, k6 템플릿)
├── p1-board/             # 프로젝트마다 폴더 하나(시작할 때 생성)
├── ...
└── 진행일지.md            # 진행 상황, 측정 요약, 결정 기록
```

## 문서

| 문서 | 내용 |
|---|---|
| [문서 규격](./docs/doc-standard.md) | README와 docs 상세 문서의 구성, 작성 원칙, 다이어그램 도구와 색상표 |
| [측정 규칙](./docs/measurement.md) | 모든 프로젝트에 공통인 측정 환경, 절차, 판정 기준, 측정 ID 규칙 |
| [진행일지](./진행일지.md) | 프로젝트별 진행 상황, 측정 요약, 설계 결정 기록 |

## 참고 자료

- 패스트캠퍼스, 「9개 프로젝트로 경험하는 대용량 트래픽 & 데이터 처리」 — 프로젝트 주제와 요구사항의 출처입니다. 강의 자료와 코드는 이 저장소에 포함하지 않습니다.
