**1. 임베딩 단계 redis 캐시 적용**

clustering/cache_redis 파일 구현
emb:{topic} 키 네임스페이스로 캐시 구현
load_embedding_cache(topic), save_embedding_cache(ids, embs, topic, ttl) 제공
run_embedding_stage 함수 로직 수정
Redis 캐시 로드 -> 신규 임베딩 생성 -> ~~
파일 기반 캐시 관련 인자 제거

**2. Redis 캐싱 레이어 도입**

api/create_app 파일 수정
캐시 백엔드 초기화 (FastAPICache.init)
redis.asyncio 클라이언트로 교체
엔드포인트별 @cache(expire=...) 데코레이터 적용
clusters/... , trends/... 관련 엔드포인트 TTL 조정

**3. Docker 환경 설정**

Dockerfile 구현 & docker-compose.yml 구현
설정 및 실행 방법은 노션 참고
의존성 업데이트 (requirements.txt)
.env 파일에 Redis 호스트,포트,DB 정보 추가 해야함
api/config 에서 Pydantic settings 로 읽어오도록 수정
cache_redis 파일은 settings 로 Redis 연결 정보 사용

**4. DB 인덱싱 도입**

Cluster 관련, Trend 관련, Keyword 관련 테이블 컬럼에 인덱스를 도입함으로써 주요 조회 쿼리 속도 개선

**5. RSS 예외처리 강화 및 한국 표준시 적용**

rss_collector 파일에서 예외 처리 강화
ZoneInfo("Asia/Seoul) 로 설정 (rss_collector & api/)

**6. 지식맵 redis 캐시 설정 통일**

api/config 파일의 settings 로 일원화
user/scrap_pipeline 파일 일부 수정
내부에서 직접 redis 클라이언트 생성하던 부분 제거
set_cache() 함수를 사용하여 최신 지식맵 반영