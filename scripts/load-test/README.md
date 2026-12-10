# 로컬 k6 부하테스트

팀원이 동일한 로컬 환경에서 MySQL, 백엔드, Prometheus, Grafana, Loki와 k6를 실행하기 위한 구성입니다. 실제 관광 데이터는 저장소에 포함하지 않습니다. TourAPI 스케줄러가 정해진 주기에 데이터를 로컬 MySQL에 적재한 뒤, DB 행 개수를 확인하고 부하테스트를 시작합니다.

> 이 환경은 변경 전후를 같은 조건에서 비교하기 위한 용도입니다. 로컬 PC와 Docker Desktop의 CPU·메모리·디스크 성능이 다르므로 결과를 운영 처리량으로 해석하지 않습니다.

## 1. 포함되는 구성

```text
compose.loadtest.yml
├─ mysql            로컬 테스트 DB
├─ redis            세션·쿠폰 제한·SSE Pub/Sub용 로컬 Redis
├─ backend          local,loadtest 프로필 백엔드
├─ prometheus       애플리케이션·k6 지표 저장
├─ grafana          공통 대시보드
├─ loki / alloy     백엔드 로그 수집
└─ k6-*             일회성 부하테스트 실행기

scripts/load-test/
├─ README.md
├─ run-with-summary.sh
├─ run-sse.sh       SSE 시나리오 간단 실행기
├─ general-api.js
├─ map-contents.js
├─ map-zoom-15.js
├─ map-zoom-15-nationwide-random.js
├─ map-zoom-15-nationwide-tourism.js
├─ guidebook-generation.js
└─ scenarios/       새 시나리오와 SSE 연결 실행기를 두는 위치
```

부하테스트 결과 JSON, MySQL 데이터, 실제 API 키는 Git에 저장하지 않습니다.

## 2. 사전 준비

- Docker Desktop
- TourAPI 스케줄러가 포함된 백엔드 코드

환경변수 예시를 복사합니다.

```bash
test -f .env.loadtest || cp .env.loadtest.example .env.loadtest
```

`.env.loadtest`는 Git에 포함되지 않습니다. 개발 DB나 운영 DB 접속 정보를 입력하지 않습니다. Compose 내부 백엔드는 Compose가 생성한 로컬 MySQL만 사용합니다.

SSE와 일반 fixture API 부하테스트에는 실제 카카오 계정이나 API 키가 필요하지 않습니다. 빈 설정이어도 Compose가 로컬 전용 placeholder를 전달해 애플리케이션을 기동합니다. 실제 TourAPI 관광 데이터를 수집하는 지도 시나리오에서만 로컬 개발용 `TOUR_API_SERVICE_KEY`를 입력하며 운영 Secret은 사용하지 않습니다.

## 3. 로컬 스택 실행

```bash
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  up -d --build
```

실행 상태를 확인합니다.

```bash
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  ps
```

접속 주소는 다음과 같습니다.

- 백엔드 API: `http://localhost:8080`
- health: `http://localhost:8081/actuator/health`
- Prometheus metrics: `http://localhost:8081/actuator/prometheus`

Prometheus는 기본 `backend`와 다중 Outbox 시나리오에서 생성할 수 있는
`kgb-outbox-loadtest-worker-2`~`4`를 함께 scrape합니다. 추가 Worker를 실행하지 않는 동안 해당
target이 `DOWN`으로 표시되는 것은 정상이며, `multi` 실행 중 수집된 시계열은 Worker 컨테이너가
정리된 뒤에도 Prometheus 보존 기간 동안 조회할 수 있습니다.

기존 부하테스트 환경에서 이 설정을 새로 받은 경우 실행 중인 Prometheus 프로세스는 설정 파일
변경을 자동으로 다시 읽지 않습니다. `multi` 실행 전에 다음 명령으로 한 번 재시작하고 Prometheus
target 목록에 추가 Worker가 `DOWN` 상태로 표시되는지 확인합니다.

```bash
docker compose --env-file .env.loadtest -f compose.loadtest.yml restart prometheus
```

- Grafana: `http://localhost:3000` (`admin` / `admin`)
- Prometheus: `http://localhost:9090`
- Loki: `http://localhost:3100/ready`

Grafana에는 `KGB Local Load Test` 대시보드가 자동으로 생성됩니다.

기존 개발용 컨테이너와 충돌하지 않도록 부하테스트 MySQL은 호스트 3308, Redis는 호스트 6380을 기본값으로 사용합니다. Prometheus는 기존 로컬 관측 환경과 동일하게 호스트 9090을 사용하며, 다른 프로세스가 9090을 사용 중이면 `PROMETHEUS_PORT`로 변경할 수 있습니다. Compose 내부 서비스는 MySQL 3306, Redis 6379, Prometheus 9090으로 통신합니다.

## 4. 관광 데이터 적재 확인

백엔드가 healthy 상태가 되더라도 관광 데이터 적재가 완료됐다는 의미는 아닙니다. TourAPI 스케줄러가 정해진 주기에 실행될 때까지 기다린 뒤 다음 명령으로 행 개수를 확인합니다.

```bash
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  exec mysql \
  mysql -ukgb -pkgb-local-password -Dkgb_local \
  --table \
  --execute="
    SELECT 'regions' AS table_name, COUNT(*) AS row_count FROM regions
    UNION ALL
    SELECT 'tourism_contents', COUNT(*) FROM tourism_contents
    UNION ALL
    SELECT 'event_details', COUNT(*) FROM event_details;
  "
```

`tourism_contents`가 0건이면 테스트를 실행하지 않습니다. 데이터 수는 TourAPI 동기화 시점에 따라 바뀔 수 있으므로 특정 숫자와 정확히 일치하는지보다, 적재가 완료됐고 비교할 두 테스트가 동일한 데이터 상태인지 확인합니다.

필요하면 백엔드 로그에서 스케줄러 실행 상태를 확인합니다.

```bash
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  logs -f backend
```

## 5. 부하테스트 회원 fixture

백엔드는 `local,loadtest` 프로필로 실행되며 시작할 때 테스트 회원, 취향, 생성권과 세션을 만듭니다.

- 기본 회원 수: 500명
- 지원 범위: 1~999명
- 기본 세션: `k6-local-session-001`부터 순차 생성
- 기본 생성권: 100

fixture에는 실제 사용자 개인정보나 실제 세션이 포함되지 않습니다. 인증 우회는 사용하지 않으며, 모든 k6 요청은 운영 코드와 동일하게 DB에서 세션을 조회하고 `lastUsedAt`을 갱신합니다.

VU는 반드시 `LOAD_TEST_USER_COUNT` 이하로 설정합니다. 회원 수를 바꾸려면 스택 시작 전에 지정합니다.

```bash
LOAD_TEST_USER_COUNT=700 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  up -d --build
```

## 6. 제공 시나리오

모든 명령은 프로젝트 루트에서 실행합니다. k6는 테스트가 끝나면 요약을 `results/load-test`에 JSON으로 저장하지만 이 파일은 Git에 커밋하지 않습니다.

### 일반 API 혼합

```bash
K6_VUS=40 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-general
```

fixture 회원별로 일반 조회 API를 정해진 비율로 호출합니다.

### 지도 이동

```bash
K6_MAP_VUS=100 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-map
```

최초 진입, 같은 지역 이동, 단계적 확대를 섞어 실제 지도 탐색에 가까운 요청을 만듭니다.

### zoom 15 상세 지도

```bash
K6_MAP_ZOOM_15_VUS=100 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-map-zoom-15
```

zoom 15 상세 조회의 공간 인덱스·캐시 변경 전후를 비교할 때 사용합니다. 비교할 때는 VU, 지역 수, 데이터 상태와 캐시 상태를 동일하게 유지합니다.

### zoom 15 전국 랜덤 조회

```bash
K6_MAP_ZOOM_15_RANDOM_VUS=500 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-map-zoom-15-nationwide-random
```

한반도 본토 90%, 제주 10% 범위에서 매 요청마다 서로 다른 zoom 15 bounds를 생성합니다. 캐시 재사용이 낮은 조건에서 hit ratio, eviction, DB 커넥션 대기와 꼬리 지연을 확인할 때 사용합니다.

### zoom 15 전국 관광 지역 탐색

```bash
K6_MAP_ZOOM_15_TOURISM_VUS=1000 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-map-zoom-15-nationwide-tourism
```

실제 관광 콘텐츠가 있는 전국 28개 지역에 VU를 고르게 배치합니다. 각 VU는 90%의 요청에서 자신의 시작 지역 주변을 이동하고, 10%의 요청에서만 다른 관광 지역으로 이동합니다. 전국 분산 사용자의 지역 내 탐색을 표현하며, 캐시 ON/OFF 비교의 주 시나리오로 사용합니다.

`K6_MAP_TOURISM_ZOOM`으로 줌을 변경하면 zoom 15의 화면 범위를 기준으로 단계마다 위·경도 span을 2배씩 조정합니다. 광역 클러스터 조회 비교는 다음처럼 같은 시나리오와 VU를 유지해 실행합니다.

```bash
K6_MAP_ZOOM_15_TOURISM_VUS=1000 \
K6_MAP_TOURISM_ZOOM=11 \
K6_MAP_CACHE_MODE=cache_on_tile_005_zoom_11 \
docker compose --env-file .env.loadtest -f compose.loadtest.yml \
  --profile loadtest run --rm k6-map-zoom-15-nationwide-tourism
```

### 가이드북 생성

```bash
K6_GENERATION_VUS=2 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-guidebook
```

BE 내부 Fake는 제거됐으므로 HTTP AI의 fake LLM·콜백 설정과 양쪽 AI_CALLBACK_TOKEN을
실행 환경에 주입해야 합니다. 이 스크립트는 FE 역할로 2초마다 BE 상태를 조회하며,
BE가 AI를 폴링하는 것은 아닙니다. 전체 제한 약 110초는 AI 큐 대기보다 짧을 수 있습니다.
트랜잭션 경계 변경의 동일 시나리오 A/B 결과와 한계는
[AI 접수 부하테스트 기록](../../docs/AI-접수-트랜잭션-부하테스트.md)을 참고합니다.

### SSE 연결 수명과 과다 연결

SSE는 응답을 장시간 유지하므로 일반적인 짧은 HTTP 요청용 k6 시나리오와 분리했습니다. `run-sse.sh`가 실제 `GET /api/v1/notifications/stream` 연결을 여러 개 열고, 지정한 시간 뒤 클라이언트 프로세스를 종료해 탭 종료나 네트워크 단절 상황을 재현합니다.

먼저 서로 다른 fixture 회원 10명으로 짧게 확인합니다.

```bash
./scripts/load-test/run-sse.sh distinct 10 30
```

이후 연결 수를 단계적으로 올립니다.

```bash
./scripts/load-test/run-sse.sh distinct 50 120
./scripts/load-test/run-sse.sh distinct 100 120
./scripts/load-test/run-sse.sh distinct 300 120
```

같은 회원이 탭을 반복해서 연 상황과 회원당 최대 5개 제한은 다음처럼 확인합니다.

```bash
./scripts/load-test/run-sse.sh same 10 60
```

- 첫 번째 인자는 `distinct` 또는 `same`이다.
- 두 번째 인자는 연결 수이며 `distinct`에서는 `LOAD_TEST_USER_COUNT`를 넘을 수 없다.
- 세 번째 인자는 연결 유지 시간(초)이다.
- 스크립트 종료 시 SSE 클라이언트만 강제 종료한다. BE 서버나 Redis를 종료하는 명령이 아니다.
- 클라이언트 종료 후 기본 35초 동안 heartbeat 정리와 Prometheus 수집을 기다린 뒤 연결 Gauge를 출력한다.

부하 중에는 `http://localhost:3000`의 `KGB Local Load Test` 대시보드에서 SSE 패널을 확인한다. 종료 뒤 `SSE — 현재 연결 수`가 테스트 전 기준선으로 돌아와야 한다. Heap은 한 번 증가할 수 있으므로 동일 시나리오를 최소 세 번 반복하고 GC 이후 기준선이 계속 상승하는지를 본다.

### Web Push Outbox Worker

실제 FCM·Mozilla·Apple Push Service를 호출하지 않고 MySQL Outbox Worker의 처리량, 재시도 적체, 다중 Worker 선점과 lease 복구를 확인한다. `local,loadtest` 프로필에서는 운영 `Push2uWebPushGateway` 대신 결정적인 테스트 Gateway가 활성화된다. 운영 프로필에서는 테스트 Gateway Bean이 생성되지 않는다.

최초에는 100건 정상 처리로 환경을 확인한다.

```bash
./scripts/load-test/run-web-push-outbox.sh run accepted 100
```

스크립트는 다음 순서로 동작한다.

1. Worker를 비활성화한 백엔드를 한 번 실행해 회원 fixture와 Flyway 스키마를 준비한다.
2. 이전 Outbox 부하테스트 데이터만 삭제한다.
3. 활성 회원·Web Push 구독·알림·PENDING Outbox를 지정한 수만큼 만든다.
4. 선택한 Push 응답 조건으로 백엔드를 재생성한다.
5. PENDING·RETRY_WAIT·PROCESSING이 모두 종료 상태가 될 때까지 기다린다.
6. 상태별 건수, 최대 시도 횟수와 전체 drain 시간을 출력한다.

다음 순서로 한 단계씩 실행한다. 앞 단계에서 drain timeout, Hikari pending 지속 또는 Worker 오류가 발생하면 다음 단계로 올리지 않는다.

```bash
# 1. 정상 처리량 기준선
./scripts/load-test/run-web-push-outbox.sh run accepted 100
./scripts/load-test/run-web-push-outbox.sh run accepted 1000
./scripts/load-test/run-web-push-outbox.sh run accepted 5000

# 2. Push Service가 200ms 느린 조건
./scripts/load-test/run-web-push-outbox.sh run slow 1000

# 3. 429 10%, 503 10%, timeout 10%와 재시도
./scripts/load-test/run-web-push-outbox.sh run mixed 1000

# 4. timeout 지속 시 최대 시도 초과와 종료 상태
./scripts/load-test/run-web-push-outbox.sh run timeout 100

# 5. 같은 MySQL을 polling하는 Worker 2개
./scripts/load-test/run-web-push-outbox.sh run multi 5000 2

# 6. PROCESSING 중 Worker 종료 후 10초 lease 복구
./scripts/load-test/run-web-push-outbox.sh run lease 100
```

`status`와 `cleanup`은 별도로 사용할 수 있다.

```bash
./scripts/load-test/run-web-push-outbox.sh status
./scripts/load-test/run-web-push-outbox.sh cleanup
```

Grafana의 `Web Push Outbox Worker` 행에서 다음 숫자를 함께 본다.

| 지표 | 의미 | 유의미한 판단 |
| --- | --- | --- |
| waiting | PENDING + RETRY_WAIT | 입력 종료 후 계속 증가하면 처리량 부족 또는 재시도 적체 |
| processing | Worker가 소유한 작업 | batch 크기 근처에서 오래 고정되면 Push 지연 또는 결과 기록 병목 |
| oldest waiting seconds | 가장 오래 기다린 작업의 나이 | 입력 종료 후에도 상승하면 사용자가 알림을 받는 지연이 계속 커지는 상태 |
| results rate | sent·retry·failed·cancelled 결과율 | 입력률보다 sent 전환률이 낮은 기간과 retry 비율 확인 |
| claim p95 | `SKIP LOCKED` batch 선점 시간 | 다중 Worker에서만 증가하면 DB 선점 경합 의심 |
| delivery p95 | Gateway 호출 + 결과 기록 시간 | slow·timeout 조건에서 예상한 만큼 증가하는지 확인 |
| batch p95 | 한 polling 회차 처리 시간 | poll 주기보다 계속 길면 다음 회차가 밀리고 적체될 수 있음 |
| claimed batch max | 실제 batch 사용량 | 항상 설정 상한이면 Worker가 처리 가능한 최대 속도로 계속 동작 중 |
| Worker errors | 예상하지 못한 내부 오류 | 정상·재시도 시나리오에서는 0이어야 함 |
| Hikari active·pending | DB connection 사용·대기 | pending이 지속되면 pool 증설보다 claim·결과 transaction과 쿼리부터 확인 |

batch histogram은 2초 timeout을 50건 순차 처리하는 약 100초 배치도 관측할 수 있도록 120초까지
기록합니다. 이를 넘는 값은 `+Inf` bucket에 포함되므로 p95뿐 아니라 timer의 count·sum과 Worker
완료 로그를 함께 확인합니다.

문제별 우선 조치는 다음과 같다.

- waiting만 증가하고 CPU·Hikari 여유가 있으면 batch 크기와 Worker 수를 같은 조건에서 한 번씩 조정한다.
- claim p95와 Hikari pending이 함께 증가하면 Worker 수를 더 늘리지 않는다. 인덱스, `SKIP LOCKED` 선점 쿼리와 짧은 transaction 경계를 먼저 확인한다.
- delivery p95만 증가하면 DB보다 외부 Push 지연이 원인이다. timeout·backoff·최대 시도를 조정하고 batch thread를 무제한으로 늘리지 않는다.
- RETRY_WAIT가 급증하되 최종 drain되면 일시 장애 복구는 정상이다. 오래된 대기 시간이 허용 지연을 넘으면 backoff와 입력률을 재검토한다.
- 다중 Worker에서 `stale_result_ignored`가 증가하면 lease보다 전송 시간이 긴지 확인한다. lease를 무조건 줄이지 말고 timeout보다 충분히 크게 둔다.
- 다중 Worker 시나리오에서는 Prometheus의 `kgb-outbox-loadtest-worker-2`~`4` target도 함께 확인한다. 실행하지 않은 추가 Worker target이 `DOWN`인 것은 정상이다.
- 처리량을 올려도 MySQL 선점과 결과 기록이 먼저 포화되면 Redis Streams나 메시지 브로커를 바로 추가하기보다 현재 DB Outbox의 처리 한계와 필요한 목표 처리량을 먼저 비교한다.

로컬 결과의 절대 처리량은 운영 용량으로 사용하지 않는다. 같은 Docker 자원, 데이터 수, batch·poll·lease 설정에서 변경 전후를 비교하는 근거로 사용한다.

## 7. Smoke test

본 테스트 전에 VU 1명으로 연결, 인증, 결과 저장을 확인합니다.

```bash
K6_MAP_VUS=1 docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm \
  -e SMOKE=true k6-map
```

## 8. 새 시나리오 추가

새 파일은 `scripts/load-test/scenarios/<scenario-name>.js`에 추가합니다. 공통 환경변수는 다음과 같습니다.

- `BASE_URL`: Compose가 자동으로 `http://backend:8080` 전달
- `VUS`: `K6_CUSTOM_VUS` 값
- `SESSION_PREFIX`: fixture 세션 접두사

예시:

```text
scripts/load-test/scenarios/search-contents.js
```

공통 runner로 실행합니다.

```bash
K6_SCRIPT=scenarios/search-contents.js \
K6_RESULT_NAME=search-contents \
K6_CUSTOM_VUS=50 \
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-custom
```

`K6_RESULT_NAME`은 결과 파일명과 Prometheus의 `testid` 태그에 사용합니다. 기존 시나리오와 다른 환경변수가 필요하면 `docker compose run -e NAME=value`로 전달합니다.

새 시나리오는 최소한 다음 항목을 포함합니다.

- 요청 성공 여부를 검사하는 `check`
- `http_req_failed` threshold
- `http_req_duration` p95 threshold
- VU마다 서로 다른 fixture 세션 사용
- 테스트 목적과 입력 데이터 조건을 설명하는 주석

### 지도 검색 병목 측정 (Issue #345)

`search-contents.js`는 `GET /api/v1/contents`의 `LOCATE` 제목 검색, 필터 JOIN, 목록·COUNT,
깊은 OFFSET과 지도 일반 조회 혼합 부하를 분리해 측정합니다. 실행 도구는 전용 MySQL에서
결과가 많은 한 글자 검색어, 최근 콘텐츠 제목, 콘텐츠가 가장 많은 광역 지역을 자동으로 찾아
같은 데이터 상태에서 반복할 수 있게 합니다.

먼저 전체 환경을 기동하고 자동 선정된 입력을 확인합니다.

```bash
cp .env.loadtest.example .env.loadtest

docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  up -d --build --wait

./scripts/load-test/run-content-search.sh discover
```

검색 입력은 필요하면 명령 실행 전 `SEARCH_COMMON_QUERY`, `SEARCH_RARE_QUERY`,
`SEARCH_NO_RESULT_QUERY`, `SEARCH_REGION_CODE`, `SEARCH_MONTH`, `SEARCH_DEEP_PAGE`로
재정의할 수 있습니다. 실제 데이터가 적재되지 않았다면 테스트하지 않고 먼저 동일한 관광 데이터
baseline을 복원합니다.

스모크와 입력 방어를 확인한 뒤 한 번에 한 시나리오만 실행합니다.

```bash
./scripts/load-test/run-content-search.sh smoke
./scripts/load-test/run-content-search.sh run validation 1 15s

./scripts/load-test/run-content-search.sh run baseline 10 1m
./scripts/load-test/run-content-search.sh run baseline 30 1m
./scripts/load-test/run-content-search.sh run baseline 50 1m

./scripts/load-test/run-content-search.sh run filter 10 1m
./scripts/load-test/run-content-search.sh run deep 10 1m
./scripts/load-test/run-content-search.sh run mixed 10 1m
```

- `baseline`: 결과가 많은·적은·없는 검색어의 목록과 COUNT 비용 비교
- `filter`: `ALL`, `PLACE`, `EVENT`, 지역과 월 AND 조합 비교
- `deep`: 같은 검색어의 첫 페이지와 깊은 OFFSET 페이지 비교
- `mixed`: 검색 70%, 지도 일반 조회 30%로 상호 영향 확인
- `validation`: 10자 초과·검색어 누락·잘못된 월·지역 요청이 400인지 확인

대표 목록과 COUNT의 실제 실행 계획은 같은 검색 입력으로 별도 저장합니다.

```bash
./scripts/load-test/run-content-search.sh explain \
  | tee results/load-test/content-search-explain.txt
```

Grafana는 각 실행 구간만 선택하고 `testid=content-search-<mode>-vu<N>` 및
`search_case` 태그로 평균·p95·p99, RPS와 실패율을 비교합니다. 함께 확인할 값은 HikariCP
active·pending·acquire, MySQL CPU, JVM CPU·Heap·GC이며, mixed에서는 `/api/v1/map/contents`
p95가 검색 부하와 함께 악화되는지도 확인합니다. 10 → 30 → 50 VU 중 오류율, Hikari pending,
DB CPU 또는 p95·p99가 비선형으로 증가하는 최초 구간을 병목 후보로 기록합니다.

테스트가 끝나면 컨테이너를 내립니다. 관광 데이터가 담긴 MySQL volume은 다음 비교를 위해
삭제하지 않습니다.

```bash
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  down
```

## 9. Grafana에서 확인할 지표

- k6 완료 요청 수, RPS, 평균, p95, p99와 최대 응답시간
- HTTP 실패율과 5xx
- 지도 API 단계별 p95
- HikariCP active, idle, pending과 acquire 시간
- JVM Heap과 애플리케이션 CPU
- MySQL CPU
- 캐시 hit ratio, size와 eviction
- SSE 현재 연결 수, 초당 open·close와 종료 사유
- SSE 평균·최대 연결 수명
- 원인 체인에서 `ClientAbortException`이 확인된 클라이언트 단절 횟수:
  `kgb_http_client_aborts_total`
- `AsyncRequestNotUsableException`은 응답 쓰기 실패·컨테이너 오류 통지·비동기 요청 완료 후 접근을
  모두 포함하므로 예외 타입만으로 client abort로 집계하지 않습니다. client abort가 아닌 경우
  `kgb_http_async_response_unusable_total`과 `event=async_response_unusable` 로그의
  status·committed·rootCauseType을 확인합니다. 이미 커밋된 응답은 예상 가능한 비동기 종료로 보고
  DEBUG, 커밋 전 발생은 원인 확인이 필요하므로 WARN으로 기록합니다.
- JVM GC pause와 live thread

SSE 메모리 누수는 단순히 Heap이 증가했다는 이유로 판단하지 않습니다. 부하 클라이언트를 모두 종료한 뒤 다음을 함께 확인합니다.

1. `kgb_notification_sse_connections`가 테스트 전 값으로 복귀한다.
2. opened와 closed 증가량의 차이가 현재 active 연결과 대체로 일치한다.
3. 동일 부하를 세 번 이상 반복해도 자연 GC 이후 Heap 기준선이 계속 상승하지 않는다.
4. live thread가 회차마다 누적되지 않는다.
5. Hikari pending이 증가하면 SSE 연결 객체보다 연결 시 세션 인증의 DB·Redis 조회를 먼저 확인한다.

Issue #267에는 실행마다 다음 형식으로 결과를 남깁니다. Heap은 부하 전, 부하 중 최대값, 연결 종료 후 자연 GC가 지난 값을 구분합니다.

| 실행 | 모드 | 연결 수 | 유지 시간 | Gauge 전/최대/후 | Heap 전/최대/후 | GC pause | Thread 전/최대/후 | 결과 |
| --- | --- | ---: | ---: | --- | --- | --- | --- | --- |
| 1 | distinct | 10 | 30초 | 0 / 10 / 0 |  |  |  |  |

각 단계는 최소 세 번 반복합니다. 로컬 PC의 절대 처리량을 운영 용량으로 해석하지 않고, 같은 자원 제한과 데이터 상태에서 변경 전후 및 반복 회복 여부를 비교합니다.

Grafana 시간 범위에는 한 번의 테스트 구간만 포함합니다. 여러 실행이 섞이면 k6 누적값과 최대값을 잘못 해석할 수 있습니다.

## 10. 종료와 초기화

컨테이너만 종료합니다.

```bash
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  down
```

MySQL, Prometheus와 Grafana 로컬 볼륨까지 삭제하려면 다음 명령을 사용합니다.

```bash
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  down -v
```

`down -v` 이후에는 관광 데이터를 다음 스케줄러 실행에서 다시 적재해야 합니다.

## 11. Git에 포함하는 파일

포함:

- `compose.loadtest.yml`
- `.env.loadtest.example`
- `scripts/load-test/**/*.js`
- `scripts/load-test/run-with-summary.sh`
- `scripts/load-test/README.md`
- `docker/observability/**`
- 부하테스트 fixture 생성 코드와 `application-loadtest.yml`

제외:

- `.env.loadtest`
- TourAPI에서 수집한 실제 데이터와 DB dump
- `results/load-test/*.json`
- Docker volume
- 실제 세션, API 키와 DB 접속 정보

## 생성 접수 지속 부하 (단일 BE 메모리 큐)

`guidebook-admission.js`는 기본 10 RPS × 10분 동안 생성 POST를 보내며 완료 폴링은 하지 않는다.
각 요청은 독립 fixture 회원을 사용하므로 6,001명 이상을 미리 준비하고
`BASE_URL`, `SESSION_PREFIX`, `RUN_ID`를 주입한다. `RATE`와 `DURATION`으로 조절한다.
CSRF 발급 GET도 요청당 1회 추가되므로 총 HTTP 요청량은 생성 POST RPS의 약 2배다.
테스트 fixture 회원 상한은 loadtest 프로필에서 10,000명이다. 인증 우회는 사용하지 않는다.

큐 지표는 `guidebook_generation_queue_waiting`, `guidebook_generation_queue_running`,
`guidebook_generation_queue_limit`로 노출한다. BE 202 접수와 실제 AI 접수·완료는
구분해서 확인한다. 3개 AI 워커가 60초씩 처리하면 10분 동안 6,000건을 완료할 수 없다.
격리 환경 종료 시 메모리 대기열은 유실되므로 결과를 먼저 집계하고 테스트 DB를 보존한다.

## 알림 생산자 fan-out 확장 검증

`local,loadtest` 프로필에서만 활성화되는 fixture/runner로 신규 행사 묶음, 관심 행사 변경,
가이드북 포함 행사 변경, 여행 일정 임박 생산자를 같은 회원 수 조건으로 실행합니다. 운영 DB나
공유 개발 DB에서는 실행하지 않습니다. fixture는 선택한 수만큼의 부하테스트 회원만 `ACTIVE`로
두어 전체 회원 대상 신규 행사 알림도 동일한 fan-out 크기로 맞춥니다.

환경을 준비합니다. `LOAD_TEST_USER_COUNT`는 가장 큰 단계 이상이어야 합니다.

```bash
cp .env.loadtest.example .env.loadtest

LOAD_TEST_USER_COUNT=5000 \
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  up -d --build mysql redis backend prometheus loki alloy grafana
```

### 1. 생산자별 단독 측정

각 생산자는 `10 → 100 → 1000 → 5000` 순서로 올립니다. 아래의 `<scenario>`와
`<member-count>`를 바꿔 한 단계씩 실행합니다.

```bash
./scripts/load-test/run-notification-fanout.sh prepare <scenario> <member-count> false
./scripts/load-test/run-notification-fanout.sh run <scenario> initial
./scripts/load-test/run-notification-fanout.sh status
./scripts/load-test/run-notification-fanout.sh run <scenario> reconciliation
./scripts/load-test/run-notification-fanout.sh status
./scripts/load-test/run-notification-fanout.sh cleanup
```

사용 가능한 `<scenario>`는 다음과 같습니다.

- `new-event`: 신규 행사 묶음 알림
- `interested-change`: 관심 행사 변경 알림
- `guidebook-change`: 가이드북 포함 행사 변경 알림
- `trip-starting`: 여행 일정 임박 알림
- `mixed`: 위 네 생산자를 한 번에 실행

예를 들어 관심 행사 변경 알림 1000명을 측정합니다.

```bash
./scripts/load-test/run-notification-fanout.sh prepare interested-change 1000 false
./scripts/load-test/run-notification-fanout.sh run interested-change initial
./scripts/load-test/run-notification-fanout.sh status
./scripts/load-test/run-notification-fanout.sh run interested-change reconciliation
./scripts/load-test/run-notification-fanout.sh status
./scripts/load-test/run-notification-fanout.sh cleanup
```

초기 실행의 예상 생성 건수는 단독 시나리오에서 회원 수와 같고, `mixed`에서는 회원 수의
4배입니다. 재실행 뒤 총 알림 수가 증가하지 않고 duplicate 메트릭만 증가해야 합니다.
변경 알림 처리는 비동기이므로 실행 API의 `202 Accepted`가 전체 완료를 뜻하지 않습니다.
`status`의 건수가 예상값에 도달하고 관련 요약 로그가 출력될 때까지 확인합니다.

### 2. Web Push Outbox 포함 측정

실제 Push Service 대신 loadtest gateway를 사용하며, 구독과 Outbox 생성·Worker 처리 비용을
포함합니다.

```bash
WEB_PUSH_OUTBOX_WORKER_ENABLED=true \
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  up -d --force-recreate backend

./scripts/load-test/run-notification-fanout.sh prepare mixed 1000 true
./scripts/load-test/run-notification-fanout.sh run mixed initial
./scripts/load-test/run-notification-fanout.sh status
./scripts/load-test/run-notification-fanout.sh cleanup
```

### 3. 가이드북 생성 완료 알림과 AI 처리 슬롯 확장

가이드북 생성 완료는 기존 `k6-guidebook` 시나리오로 별도 측정합니다. 운영 슬롯 3을 기준선으로
삼고 로컬에서만 10, 20으로 올려 callback과 완료 알림이 동시에 몰릴 때의 한계를 찾습니다.

```bash
AI_GENERATION_SUBMISSION_CONCURRENCY=10 \
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  up -d --force-recreate backend

K6_GENERATION_VUS=10 \
docker compose \
  --env-file .env.loadtest \
  -f compose.loadtest.yml \
  --profile loadtest run --rm k6-guidebook
```

AI 서버도 같은 callback token을 사용하고 fake LLM 지연을 실제 평균에 가깝게 설정합니다. 슬롯을
20으로 올릴 때는 BE 환경변수와 AI worker 수를 함께 올립니다. 슬롯 확장 전후에 Hikari pending,
connection acquire 시간, callback 5xx, 알림 생성 실패와 누락을 비교합니다.

### 4. 관측과 정리

Grafana에서는 생산자·phase별 생성 건수, 실패·중복, duration, HikariCP, HTTP 5xx, JVM CPU·Heap,
`web_push_outbox` 상태와 처리 지연을 함께 봅니다. 각 단계는 동일 조건으로 3회 반복하고 실행마다
fixture를 정리합니다.

```bash
./scripts/load-test/run-notification-fanout.sh status
./scripts/load-test/run-notification-fanout.sh cleanup
```
