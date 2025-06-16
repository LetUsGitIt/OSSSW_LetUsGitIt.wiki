## 🖥️ 프론트엔드

### 📄 주요 파일

- `Login.tsx`: 로그인 폼, access token 저장 및 상태 갱신
- `SignupPage.tsx`: 회원가입 폼 및 API 요청 처리
- `useLogoutWatcher.ts`: 로그아웃 상태 자동 감지 및 리디렉션
- `services/auth.ts`: 로그인/인증 관련 API 함수
- `AuthContext.tsx` (추정): 로그인 상태 전역 관리

---

### 📌 로직 흐름

#### ✅ 1. 로그인

- `Login.tsx`에서 이메일/비밀번호 입력 → `/users/login` 호출
- 성공 시:
  - 응답에서 access_token 추출
  - `AuthContext`를 통해 전역 로그인 상태 저장
  - localStorage에 access token 저장
  - 메인 페이지(`from` 경로)로 이동
- 실패 시 alert 표시

```tsx
const res = await login(email, password);  // access_token 포함
authLogin(res.access_token);               // 전역 상태 반영
navigate(from, { replace: true });
```

#### ✅ 2. 회원가입

- `SignupPage.tsx`에서 사용자 정보 입력 → `/users/signup` 호출
- 비밀번호 일치 여부 및 이메일 형식/중복 검사
- 성공 시 `/signup/complete`로 이동

```tsx
await fetch("/users/signup", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ user_name, email, password, password_chk }),
});
```

#### ✅ 3. 인증 정보 확인

- 로그인 후, 다른 페이지에서 사용자 정보를 확인할 때
- `checkAuth()` → `/users/me` 호출
- access token이 만료된 경우 null 반환

#### ✅ 4. 자동 로그아웃 감지

- `useLogoutWatcher.ts` 훅
- localStorage의 `accessToken` 삭제 감지 시 → 로그아웃 처리 및 `/` 리디렉션

---

## 🧠 기술적 고려사항

| 고려사항              | 처리 방식 |
|-----------------------|-----------|
| ✅ access token 저장  | localStorage (전역 context에도 저장) |
| ✅ refresh token 관리 | 서버에서 httpOnly 쿠키로 관리 |
| ✅ 인증 만료 감지     | `/users/me` 401 → 로그인 상태 해제 |
| ✅ 로그아웃 상태 감지 | `storage` 이벤트 감지 (`useLogoutWatcher`) |
| ✅ 로그인 후 이동     | `useLocation().state.from` 사용 (리디렉션 지원) |
---
## 🛠️ 백엔드

### 📄 주요 파일
- models/user.py
- api/routes/user.py
- api/utils/auth.py
- api/utils/token.py

---

### 📌 엔드포인트 정리

#### ✅ 1. 회원가입

```
POST /signup
```

- 요청: `user_name`, `email`, `password`, `password_chk`
- 검증:
  - 비밀번호 일치 여부
  - 이메일 형식 유효성
  - 이메일 중복 여부
- 성공 시 사용자 정보 반환

#### ✅ 2. 로그인

```
POST /login
```

- 요청: `email`, `password`
- 비밀번호 검증 후 JWT 발급
- 응답:
  - `access_token` (응답 body)
  - `refresh_token` (HTTP-only 쿠키)

#### ✅ 3. 사용자 정보 확인

```
GET /me
```

- 요청 헤더: `Authorization: Bearer <access_token>`
- 토큰 유효 시 사용자 정보 반환

#### ✅ 4. 로그아웃

```
POST /logout
```

- `refresh_token` 쿠키 삭제

#### ✅ 5. 액세스 토큰 재발급

```
POST /refresh
```

- 요청 쿠키: `refresh_token`
- refresh_token이 유효하고 재사용되지 않았을 경우
  - 새 `access_token` 과 새 `refresh_token` 발급
- 재사용 탐지 및 짧은 주기 요청 감지 로깅 포함

---

## 🧠 기술적 고려사항

| 고려사항              | 처리 방식 |
|-----------------------|-----------|
| ✅ 패스워드 해싱     | `passlib.hash.bcrypt` 사용 |
| ✅ 토큰 서명         | `jose.jwt` 사용, HS256 알고리즘 |
| ✅ Access/Refresh 분리 | `type: access`, `type: refresh` 구분 필드 포함 |
| ✅ Refresh Rotation   | refresh_token마다 고유 jti 부여 및 DB에 저장 |
| ✅ 재사용 방지       | DB의 jti와 비교 후 불일치 시 재사용 감지 |
| ✅ Token fallback     | access 실패 시 쿠키 기반 refresh fallback (`get_current_user_flexible`) |
| ✅ CSRF 방지          | refresh_token은 HTTP-only + SameSite 설정 |
| ✅ 짧은 주기 탐지     | 10초 이내 중복 refresh 요청은 차단

---

## 🖼️ 전체 아키텍처 구조

```
[User]
  ⇅  (email/password, token)

[Frontend: React]
  - Login.tsx
  - AuthContext.tsx

  ⇅

[Backend: FastAPI]
  - /signup
  - /login
  - /logout
  - /me
  - /refresh

  ⇅

[Database: SQLAlchemy]
  - User (id, email, password, refresh_token_id, last_token_used_at)
```

---

## 🧪 테스트 방법

1. `/signup` → 회원가입 시도 (중복/형식 오류 포함 케이스 확인)
2. `/login` → 올바른 로그인 시 access + refresh 토큰 확인
3. `/me` → access_token 포함 시 사용자 정보 조회 성공
4. `/refresh` → refresh_token 포함 시 새 access_token 발급
5. `/logout` → refresh_token 쿠키 삭제됨 확인
6. 재사용된 refresh_token 또는 너무 잦은 요청 시 오류 응답 확인

---

## 📎 관련 기술 스택
#### 프론트엔드
- React + TypeScript  
- React Router  
- Axios  
- TailwindCSS  
- localStorage / Context API  
- HTTP-only 쿠키 (refresh token)
#### 백엔드
- FastAPI + SQLAlchemy  
- passlib[bcrypt]  
- python-jose (JWT)  
- React + Axios (with Authorization)  
- Docker + docker-compose