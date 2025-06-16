---

# 🚀 Redis 캐싱 시스템 설계 및 적용 문서

## 🧩 적용 목적 및 개요

* 대용량 데이터/AI 파이프라인의 중복 연산 최소화,
  주요 API 응답 속도 개선, 서비스 확장성을 위해 **Redis 기반의 고속 캐싱 레이어**를 도입
* 임베딩/지식맵 등 계산량이 많은 결과물,
  트렌드/클러스터 등 빈번 조회 데이터는 Redis 캐시에 저장하여
  효율적 리소스 사용과 실시간 서비스를 동시에 달성

---

## 🛠️ 적용 구조 및 구현 파일

| 파일명                                | 설명                                               |
| ---------------------------------- | ------------------------------------------------ |
| `clustering/cache_redis.py`        | 임베딩 벡터 캐시 (emb:{topic}) 네임스페이스, 로드/저장 함수 제공      |
| `api/create_app.py`                | FastAPICache/Redis 캐싱 레이어 전체 초기화, TTL/데코레이터 적용   |
| `user_scrap_pipeline.py`           | 지식맵 생성 시 redis 캐싱(set\_cache) 사용, 로직 통일          |
| `api/config.py`                    | Redis 연결정보 (host, port, db 등) 환경변수(settings)로 관리 |
| `tasks/daily_trend.py`             | 트렌드 데이터 캐싱 레이어 연동                                |
| `requirements.txt`                 | redis, fastapi-cache2, redis.asyncio 등 의존성 추가    |
| `Dockerfile`, `docker-compose.yml` | Redis 서비스 컨테이너화, 환경변수 주입                         |

---

## 💡 적용 방식별 상세 설명

### 1. **임베딩 벡터 캐싱**

* **파일:** `clustering/cache_redis.py`
* **핵심 기능:**

  * 임베딩 벡터를 `emb:{topic}` 네임스페이스로 Redis에 저장/조회
  * **save\_embedding\_cache(ids, embs, topic, ttl)**: 주어진 ID/임베딩을 캐시 저장
  * **load\_embedding\_cache(topic)**: 캐시에서 해당 토픽 임베딩 조회
  * 기존 파일 캐시 인자 제거, **Redis만 단일 캐시 계층**으로 단순화
* **적용 효과:**

  * 같은 데이터 임베딩 중복 방지
  * 추후 재학습/재분류 시 리소스 절감

---

### 2. **지식맵(사용자별 키워드 그래프) 캐시**

* **파일:** `user_scrap_pipeline.py`, `api/config.py`
* **핵심 기능:**

  * 사용자별 최신 지식맵(키워드 노드/간선 그래프)을
    `user:{user_id}:knowledge_map` 키로 Redis에 저장/조회
  * **set\_cache()** 함수로 캐싱, settings 기반 Redis 연결정보 일원화
  * 내부에서 직접 redis 클라이언트 생성 코드 제거 → **공통 캐시 유틸만 사용**
* **적용 효과:**

  * 사용자가 스크랩할 때마다 빠르게 지식맵을 생성/반영
  * 불필요한 중복 생성 방지, TTL 관리로 자동 갱신

---

### 3. **FastAPI Redis 캐싱 레이어(API 엔드포인트)**

* **파일:** `api/create_app.py`
* **핵심 기능:**

  * FastAPICache 미들웨어 초기화:
    `FastAPICache.init(RedisBackend(redis_client), prefix="fastapi-cache")`
  * **redis.asyncio** 클라이언트 채택 (비동기 지원)
  * 클러스터/트렌드 관련 엔드포인트에
    `@cache(expire=...)` 데코레이터 적용, TTL(예: 5\~15분)로 설정

    * `/clusters/today`
    * `/clusters/today/{cluster_id}/articles`
    * `/trends/weekly` 등
* **적용 효과:**

  * API 빈번 조회에도 DB/AI 연산 최소화
  * 캐시 유효시간 내 반복 호출은 Redis에서 즉시 응답
  * TTL 만료 후 재계산 자동 반영 (실시간성 유지)

---

### 4. **환경 및 설정 일원화**

* **파일:** `.env`, `api/config.py`, `Dockerfile`, `docker-compose.yml`
* **핵심 기능:**

  * Redis 호스트/포트/DB 등 환경변수를
    `.env` 파일에 정의하고 Pydantic settings로 불러옴
  * Docker 컨테이너 환경에서도 `.env` 자동 주입,
    docker-compose에서 Redis 서비스 자동 실행
  * requirements.txt에 redis, fastapi-cache2 등 의존성 명시

---

### 5. **DB 인덱싱 및 성능 최적화(연계)**

* **파일:** models, migrations
* **핵심 기능:**

  * Cluster, Trend, Keyword 등 조회용 컬럼에 인덱스 추가
  * 대용량 데이터에서도 Redis 캐시+DB 인덱스로 쿼리 성능 극대화

---

## 🧠 기술적 고려사항 및 장점

* **비동기/멀티프로세스 환경 최적화**
  → redis.asyncio, FastAPICache 등 최신 패턴 적용
* **키 네임스페이스로 충돌 방지**
  → emb:{topic}, user:{id}\:knowledge\_map 등 명확한 prefix
* **TTL 관리로 데이터 최신성/부하분산**
  → 적절한 expire값, 자동 갱신 정책 적용
* **설정 통일(Pydantic Settings, .env)**
  → 개발/운영 환경 이관/확장 용이

---

## 🚩 도입 효과 및 개선점

* **임베딩/지식맵 재연산 최소화**로 서버 리소스 절감
* **API 응답 속도/실시간성 향상**
* **대용량 트래픽/사용자 증가에도 유연하게 확장**
* 향후 캐시 무효화 정책/분산 캐싱, 클러스터 모드 적용도 용이

---

## 📎 관련 스택

* Python, FastAPI, redis, fastapi-cache2, redis.asyncio
* Docker, Docker Compose, .env 환경 변수 관리

---

> **참고:**
> 캐시 TTL은 실제 서비스 상황/성능/사용 패턴에 따라
> 실험적으로 조정하는 것이 좋습니다.
