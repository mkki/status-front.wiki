# HTTP Client 설계

## 상태

Accepted

## 상황

Fetch API 기반 자체 HTTP 클라이언트에 JWT 인증과 401 재시도 로직을 얹었습니다. 토큰은 HttpOnly 쿠키로 교환되며, 클라이언트는 `credentials: 'include'`로 쿠키를 실어 보내는 방식이라 토큰 값을 메모리에 보관하지 않습니다 (`src/shared/api/api-client.ts:36`).

운영에서 드러난 문제는 401 재시도 경로였습니다. 401을 받으면 `/auth/me`로 세션을 확인하고 `/auth/refresh`로 토큰을 갱신한 뒤 원요청을 다시 보내는데, 갱신 요청 자체가 또 401을 받으면 같은 흐름이 무한 반복됩니다.

## 결정

- 401 순환 방지: `RequestOptions`에 `_retry` 불리언 플래그를 두고, 재시도 요청에는 `_retry: true`를 실어 다시 401이 와도 재시도 분기를 건너뛰도록 했습니다. 재시도는 요청당 1회로 제한되며, 세션 확인이 실패하면 현재 경로를 `redirect` 쿼리로 실어 `/login`으로 이동합니다 (`src/shared/api/api-client.ts:14`, `src/shared/api/api-client.ts:39-54`).
- 토큰 전달: 별도의 Authorization 헤더 주입 없이 HttpOnly 쿠키에 위임합니다. 클라이언트는 Zustand `authStore`를 직접 import하지 않습니다 (`src/features/auth/model/auth-store.ts`는 사용자 프로필만 보관). 다만 `api-client`가 `@/features/auth/api/auth`의 `authenticateUser`, `refreshAccessToken`을 직접 import하고 있어 `shared → features` 방향의 레이어 역전이 남아 있습니다 (`src/shared/api/api-client.ts:1`). 초기 노트에 적혀 있던 `TokenProvider` 주입 방식은 실제 코드에는 도입되지 않았습니다.

## 결과

- 401 무한 루프는 플래그로 차단되지만, `/auth/me`와 `/auth/refresh` 자체가 재시도 대상이 되면 첫 호출이 실패해도 두 번째 시도에서 `_retry: true`로 끊어집니다. 토큰 메모리 보관을 하지 않아 XSS 노출 면적이 줄어드는 대신, 로컬 개발 환경에서 쿠키 설정 (SameSite, 도메인) 이슈에 민감합니다.
- 레이어 역전 문제는 남아 있습니다. `shared/api`가 `features/auth/api`를 참조하므로 순환 빌드 이슈는 없지만 FSD 계층 규칙상 이상적이지 않습니다. 인터페이스 주입 혹은 `shared/api`로 인증 원시 함수를 옮기는 후속 정리가 가능합니다.
- 자체 클라이언트 운영은 가능하나 테스트와 에러 케이스 유지보수 부담이 남아 있습니다. 후속 프로젝트에서는 검증된 라이브러리 사용을 고려합니다. 기존 사용법 문서는 `HTTP-Client.md`에 분리되어 유지됩니다.
