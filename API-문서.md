## 📑 API 명세서

### 🟪 user
- **POST** `/users/signup`  
  → 회원 가입

- **POST** `/users/login`  
  → 로그인

---

### 🟫 note
- **POST** `/users/notes`  
  → 노트 생성

- **GET** `/users/notes`  
  → 노트 최신순으로 전체 조회

- **GET** `/users/notes`  
  → 노트 제목 검색 조회

- **GET** `/users/notes/{noteId}`  
  → 노트 하나 조회

- **PUT** `/users/notes/{noteId}`  
  → 노트 수정

- **PUT** `/users/notes/{noteId}/delete`  
  → 노트 삭제

---

### 🟨 scrap
- **POST** `/users/articles/{articleId}/scrap`  
  → 기사 스크랩

- **GET** `/users/scraps`  
  → 스크랩 기사 전체 조회

- **GET** `/users/scraps`  
  → 스크랩 기사 제목 검색 조회

- **PUT** `/users/articles/{articleId}/unscrap`  
  → 스크랩 해제

- **GET** `/users/scraps/{scrapId}/notes`  
  → 스크랩 기사별 관련 노트 조회

---

### 🟥 knowledge_map
- **POST** `/users/knowledge_maps`  
  → 지식맵 생성

- **GET** `/users/knowledge_maps/graph`  
  → 지식맵 조회

- **GET** `/keywords/{keywordId}/clusters/notes`  
  → 키워드 포함 노트 조회

- **GET** `/keywords/{keywordId}/clusters/articles`  
  → 키워드 포함 스크랩 기사 조회

---

### 🟩 cluster
- **GET** `/clusters/today`  
  → 최신 클러스터 전체

- **GET** `/clusters/today/{cluster_id}/articles`  
  → 클러스터별 전체 기사 리스트

- **GET** `/keywords/today`  
  → 최신 클러스터 키워드만 조회

---

### 🟦 trend
- **GET** `/trends/weekly`  
  → 주간 이슈 변화

- **GET** `/trends/search?keyword={키워드}`  
  → 특정 키워드 주간 트렌드 변화

- **GET** `/trends/suggested-keywords`  
  → 일주일간 이슈 키워드 조회
