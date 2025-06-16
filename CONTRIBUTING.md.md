# 기여 가이드 (CONTRIBUTING.md)

OSSSW\_LetUsGitIt 프로젝트에 기여해 주셔서 감사합니다! 버그 제보, 기능 개선, 문서 업데이트, 테스트 작성, 코드 기여 등 모든 형태의 기여를 환영합니다.

---

## 시작하기

1. 저장소를 포크합니다: `https://github.com/jihuuuu/OSSSW_LetUsGitIt`
2. 포크한 저장소를 로컬에 클론합니다:

   ```bash
   git clone https://github.com/<사용자명>/OSSSW_LetUsGitIt.git
   cd OSSSW_LetUsGitIt/project
   ```
3. 작업할 브랜치를 만듭니다:

   ```bash
   git checkout -b feat/내-기능
   ```
4. 의존성을 설치합니다:

   ```bash
   cd project
   pip install -r requirements.txt
   ```

   프론트엔드는:

   ```bash
   cd ../frontend
   npm install
   ```

## 행동 강령

프로젝트에 참여하는 모든 분은 [행동 강령(CODE\_OF\_CONDUCT.md)](https://github.com/jihuuuu/OSSSW_LetUsGitIt/blob/main/CODE_OF_CONDUCT.md)를 준수해주세요.

## 변경 사항 제출 방법

1. 기능별 브랜치에서 작업하세요.
2. 모든 테스트가 통과하고 린터가 성공하는지 확인합니다.
3. 커밋 메시지는 프로젝트의 규칙을 따릅니다.
4. 로컬 브랜치를 원격에 푸시합니다:

   ```bash
   git push origin feat/내-기능
   ```
5. GitHub에서 이 프로젝트의 `main` 브랜치로 Pull Request를 엽니다.

## 개발 워크플로우

* `main` 브랜치는 항상 배포 가능한 상태를 유지합니다.
* 기능이나 버그 수정마다 별도의 브랜치를 생성해주세요.
* PR을 생성한 뒤 리뷰어를 지정하고, CI 통과 후 머지합니다.

## 코딩 표준

* **Python**: PEP8 준수, `black`, `flake8` 사용
* **TypeScript/React**: ESLint(Airbnb 스타일)와 Prettier 사용
* **커밋 메시지**:

  ```
  <타입>: <제목>

  ### 주요 변경 사항
  ### 개선 및 논의 사항
  ### 실행 방법
  ```

## 이슈 보고

이슈를 보고할 때는 다음을 포함해주세요:

* 명확한 제목과 설명
* 재현 방법
* 기대 동작 vs 실제 동작
* 사용 환경(OS, Python/Node 버전 등)

## 기능 요청

* 기존 이슈를 먼저 검색하세요.
* 없다면 새 이슈를 열고, 문제 설명과 제안하는 해결책을 포함해주세요.


## 문서화

* 코드 변경 시 관련 문서(README, Wiki 등)를 함께 업데이트해주세요.

## 라이선스

기여함으로써 본 프로젝트의 **MIT 라이선스**에 동의하게 됩니다.