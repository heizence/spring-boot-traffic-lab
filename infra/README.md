# 🧱 공통 인프라

9개 프로젝트가 함께 쓰는 로컬 인프라입니다. 측정 조건(리소스 제한, 포트, 버전)은 [측정 규칙](../docs/measurement.md)과 같고, 설정 파일은 이 폴더에 직접 작성합니다.

## 1. 구성 요소와 버전

| 구성 요소 | 이미지 버전 | 쓰는 프로젝트 |
|---|---|---|
| MySQL | 8.4 | P1, P3, P5, P8(레거시), P9 |
| PostgreSQL | 17 | P8(신규) |
| Redis | 8 | P1, P2, P3, P4, P5, P9 |
| Kafka | 4.x (KRaft, ZooKeeper 없음) | P4, P5, P8, P9 |
| Prometheus | 최신 안정판, 버전 고정 | 전체 |
| Grafana | 최신 안정판, 버전 고정 | 전체 |

`latest` 태그는 쓰지 않는다. 버전이 바뀌면 측정값을 비교할 수 없다.

### 1-1. 프로젝트 전용 구성 요소

공통 Compose에 넣지 않고, 해당 프로젝트를 할 때 그 프로젝트 폴더에서 따로 띄운다.

| 구성 요소 | 프로젝트 |
|---|---|
| Cassandra 5 | P5 |
| flagd | P7 |
| RabbitMQ 4 | P8 |
| kind 또는 k3d, Helm, Mailpit | P9 |
| LocalStack(로컬), AWS 계정 | P6 |

## 2. 포트

이 PC는 Homebrew의 PostgreSQL 14(5432)와 Redis(6379)가 서비스로 떠 있다. 충돌을 피하려고 컨테이너는 기본 포트에 10000을 더한 호스트 포트를 쓴다.

| 구성 요소 | 컨테이너 포트 | 호스트 포트 |
|---|---|---|
| MySQL | 3306 | 23306 |
| PostgreSQL | 5432 | 15432 |
| Redis | 6379 | 16379 |
| Kafka | 9092 | 19092 |
| Prometheus | 9090 | 19090 |
| Grafana | 3000 | 13000 |

> **예외** MySQL은 호스트 포트 13306을 이 PC의 다른 업무용 MySQL 컨테이너가 쓰고 있어서 **23306**을 쓴다(2026-12-22 결정).

## 3. 리소스 제한

| 대상 | CPU | 메모리 |
|---|---|---|
| 앱 컨테이너 | 2 | 2GB (힙 1GB) |
| MySQL, PostgreSQL, Redis, Kafka 각각 | 2 | 4GB |
| k6 | 호스트에서 실행, 제한 없음 | |

이 PC(M3 Max 16코어, 48GB)는 제한을 걸지 않으면 단순한 구현도 성능 목표를 넘습니다. 측정할 때는 반드시 제한을 건 상태로 잽니다([측정 규칙 3](../docs/measurement.md#3-리소스-제한)).

## 4. 폴더

| 폴더 | 넣을 것 |
|---|---|
| `infra/` 바로 아래 | `docker-compose.yml`. 구성 요소별로 파일을 나누고 싶으면 `compose.*.yml`로 나눠도 된다 |
| `mysql/init/` | 컨테이너가 처음 뜰 때 실행할 SQL(데이터베이스·계정 생성) |
| `mysql/conf/` | `my.cnf`(문자셋, 버퍼 풀 크기, 슬로우 쿼리 로그) |
| `postgres/init/` | P8 신규 DB 초기화 SQL |
| `redis/` | `redis.conf`(maxmemory, maxmemory-policy, AOF) |
| `redis/sentinel/` | P2·P4 Sentinel 설정(마스터 1, 레플리카 2, 센티널 3) |
| `kafka/` | 브로커 설정 메모, 토픽 생성 스크립트. P4는 브로커 3대 구성 |
| `prometheus/` | `prometheus.yml`(앱 Actuator, redis_exporter, mysqld_exporter 수집 대상) |
| `grafana/provisioning/datasources/` | Prometheus 데이터소스 자동 등록 |
| `grafana/provisioning/dashboards/` | 대시보드 자동 등록 설정 |
| `grafana/dashboards/` | 대시보드 JSON(JVM, HTTP, HikariCP, Redis, Kafka) |
| `k6/lib/` | 공통 함수(로그인, 응답 확인, thresholds 기본값) |
| `k6/templates/` | 시나리오 틀: constant-arrival-rate(목표 RPS 고정), ramping-arrival-rate(한계 탐색), spike, soak |

프로젝트별 k6 스크립트와 시드 데이터 스크립트는 각 프로젝트 폴더(`p1-board/` 등)에 둔다.

## 5. 완료 기준

- [ ] `docker compose up -d` 후 모든 컨테이너가 healthy
- [ ] 모든 컨테이너에 리소스 제한 적용(`docker stats`로 확인)
- [ ] Prometheus Targets 화면에서 수집 대상이 모두 UP
- [ ] Grafana에 데이터소스와 JVM·HTTP 대시보드가 자동으로 뜸
- [ ] k6 템플릿 하나를 빈 앱에 돌려 thresholds 통과·실패 판정이 나옴
- [ ] `docker compose down -v` 후 다시 올려도 같은 상태로 재현됨
