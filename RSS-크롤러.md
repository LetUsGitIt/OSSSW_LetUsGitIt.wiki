<html>
<body>

<h1>📡 RSS 크롤러 기능 문서</h1>
<h2>🔧 기능 개요</h2>
<p>외부 뉴스 사이트의 RSS 피드를 주기적으로 수집하여, 새롭게 발행된 뉴스 기사를 데이터베이스에 저장합니다. 크롤링은 스케줄러에 의해 주기적으로 실행되며, 파싱된 뉴스 데이터는 후속 클러스터링 및 트렌드 분석의 기반이 됩니다.</p>
<hr>
<h2>🛠️ 백엔드</h2>
<h3>📄 주요 파일</h3>
<ul>
<li>
<p><code inline="">collector/rss_collector.py</code></p>
</li>
<li>
<p><code inline="">rss_list.py</code></p>
</li>
<li>
<p><code inline="">database/article.py</code></p>
</li>
<li>
<p>(스케줄러: <code inline="">create_app.py</code> or 별도 task)</p>
</li>
</ul>
<hr>
<h3>✅ 주요 클래스 및 함수</h3>
<h4>1. RSS 피드 목록 정의</h4>
<ul>
<li>
<p><code inline="">rss_list.py</code><br>
크롤링할 뉴스 RSS 피드 URL 목록 및 메타데이터 관리</p>
</li>
</ul>
<h4>2. RSS 피드 파싱 &amp; 기사 저장</h4>
<pre><code class="language-py">def parse_and_store():
    ...
</code></pre>
<ul>
<li>
<p>모든 RSS URL 순회 → 피드 파싱 → 새 기사만 데이터베이스에 저장</p>
</li>
<li>
<p>중복 방지(링크 해시, 발행일 중복 등 체크)</p>
</li>
<li>
<p>파싱 오류 발생 시 로깅</p>
</li>
</ul>
<h4>3. 스케줄러 연동</h4>
<ul>
<li>
<p><code inline="">create_app.py</code> 등에서 주기적으로 <code inline="">parse_and_store()</code> 함수 실행</p>
</li>
<li>
<p>예시: APScheduler, Celery Beat 등 활용</p>
</li>
</ul>
<hr>
<h3>📌 동작 흐름</h3>
<ol>
<li>
<p><strong>RSS 피드 URL 목록 로드</strong></p>
<ul>
<li>
<p><code inline="">rss_list.py</code>에서 수집 대상 RSS/Atom 피드 목록 불러옴</p>
</li>
</ul>
</li>
<li>
<p><strong>피드 파싱 및 새 기사 추출</strong></p>
<ul>
<li>
<p>각 URL에 대해 feedparser 등 라이브러리로 RSS 파싱</p>
</li>
<li>
<p>제목/링크/요약/발행일 등 추출</p>
</li>
</ul>
</li>
<li>
<p><strong>중복 기사 필터링</strong></p>
<ul>
<li>
<p>DB에 이미 존재하는 링크/해시 값은 제외</p>
</li>
</ul>
</li>
<li>
<p><strong>DB 저장</strong></p>
<ul>
<li>
<p>새 기사만 SQLAlchemy 모델(<code inline="">Article</code>)에 저장</p>
</li>
</ul>
</li>
<li>
<p><strong>로깅 및 예외 처리</strong></p>
<ul>
<li>
<p>파싱 실패/저장 실패 시 로그 기록</p>
</li>
</ul>
</li>
</ol>
<h2>⚙️ 기술적 고려사항</h2>

항목 | 처리 방식
-- | --
피드 파싱 | feedparser 등 라이브러리 사용
중복 방지 | 링크 해시 또는 유니크 제약 사용
스케줄링 | APScheduler/Celery Beat 등 활용
저장 | SQLAlchemy ORM (Article 모델)
로깅 | 표준 logging, 에러 시 롤백 및 경고


<hr>
<h2>📎 관련 기술 스택</h2>
<ul>
<li>
<p>Python (feedparser, SQLAlchemy)</p>
</li>
<li>
<p>FastAPI (백엔드 프레임워크)</p>
</li>
<li>
<p>APScheduler, Celery (스케줄러/비동기)</p>
</li>
<li>
<p>MySQL (DB)</p>
</li>
</ul>
<hr>
<h2>변경/수정 내역</h2>
<ul>
<li>
<p>RSS 피드 리스트 <code inline="">rss_list.py</code>로 분리</p>
</li>
<li>
<p>크롤러 코드 feedparser → DB 저장까지 단일 함수화</p>
</li>
<li>
<p>DB 저장 시 link_hash 중복 체크 로직 개선</p>
</li>
<li>
<p>신규 기사에만 트리거 알림/후처리 연동</p>
</li>
<li>
<p>스케줄러 설정 환경 변수화 (간격, 타임존 등 조절)</p>
</li>
</ul>
<hr>
<h2>🧠 확장 아이디어</h2>
<ul>
<li>
<p>피드별 수집 주기 개별 설정</p>
</li>
<li>
<p>이미지/저자 정보 등 추가 메타데이터 수집</p>
</li>
<li>
<p>크롤링 실패 알림/Slack 연동</p>
</li>
<li>
<p>해외 미디어, 다국어 뉴스 추가 지원</p>
</li>
</ul>
<hr>
<h2>기타</h2>
<ul>
<li>
<p>크롤러 관련 장애/이슈 발생 시 Slack 또는 이메일 알림 예정</p>
</li>
<li>
<p>실제 기사 전문은 저장하지 않으며, 원본 링크만 보존</p>
</li>
<li>
<p>크롤링 정책 및 robots.txt 항상 준수</p>
</li>
<li>
<p>모든 크롤링 코드는 오픈소스 학습·연구 목적</p>
</li>
</ul>
<hr>
<blockquote>
<p>RSS 크롤러 관련 문의/피드백은 GitHub Issues에 남겨주세요!</p>
</blockquote>
<pre><code>필요시 더 상세하게(코드별 주석 등) 확장 가능합니다.  
포맷/섹션 더 추가하거나 표 스타일, 코드 영역 강조 등 원하는 위키 스타일 있으면 말씀해 주세요!
</code></pre></body></html><!--EndFragment-->
</body>
</html>