# WebView 연동

## 상태

Accepted

## 상황

React Native 앱의 WebView 연동 과정에서 세 가지 이슈가 관찰되었습니다. 각각의 원인과 발현 경로가 달라 분리해서 정리합니다.

- 안드로이드에서 네이티브가 `postMessage`로 보낸 메시지가 웹 쪽에서 수신되지 않는 문제가 있었습니다. iOS에서는 동일한 코드로 정상 동작했습니다.
- 웹 라우팅에서 auth guard가 비동기 타이밍 문제로 비정상 동작하는 경우가 있었습니다. 인증 상태 조회가 끝나기 전에 라우팅 분기가 먼저 실행되어 보호 라우트가 흔들렸습니다.
- 로그아웃 후 앱을 재접속하면 access token이 여전히 파싱되는 현상이 있었습니다. 웹에서는 토큰이 제거된 상태였으나 앱 쪽 컨텍스트에서 잔존 세션이 읽혔습니다.

## 결정

- 메시지 수신 리스너는 `window`와 `document` 두 객체에 모두 등록합니다. 안드로이드 WebView는 `document` 객체로 메시지를 전달하고, iOS WebView는 `window` 객체로 전달하기 때문에 한쪽만 걸면 플랫폼 한쪽에서 수신이 누락됩니다. 해당 처리는 `src/features/auth/model/use-social-auth.ts:211-219`, `src/features/upload-image/model/use-upload-image.ts:26-34`에 있습니다.
- auth guard는 인증 상태 확인 요청이 끝난 뒤에만 라우팅을 수행합니다. `src/app/layouts/private-layout.tsx`에서 `useAuthenticateUser`의 `isLoading` 동안 `Loading`을 반환하고, 에러나 미인증 상태가 확정된 뒤에 `Navigate`를 호출합니다. 로그인/로그아웃/회원 탈퇴처럼 사용자 액션 직후의 라우팅은 react-query mutation의 `onSettled` 콜백에서 수행해 성공/실패에 관계없이 한 번만 이동하도록 맞췄습니다. `src/features/auth/api/use-post-sign-out.ts:23-25`, `src/features/auth/api/use-post-withdrawal.ts:22-24`, `src/pages/sign-in/sign-in-page.tsx:52-54`를 참고합니다.
- RN WebView의 `sharedCookiesEnabled` 옵션은 기본값 false를 유지합니다. true로 두면 브라우저 쿠키가 앱으로 동기화되어 로그아웃 이후에도 세션이 잔존할 수 있습니다. 해당 옵션은 앱 쪽 WebView 컴포넌트에서 설정하는 값이라 웹 저장소에서는 코드 레퍼런스가 없고, 앱 저장소에서 확인해야 합니다.

## 결과

웹과 앱의 세션 저장소가 격리되어, 웹에서 로그아웃한 상태가 앱 재접속 시점에도 일관되게 반영됩니다. 안드로이드와 iOS 사이의 메시지 수신 동작도 한 방향으로 정렬되어 디버깅 비용이 줄어듭니다. 쿠키 공유가 필요한 시나리오가 새로 생기면 `sharedCookiesEnabled` 정책을 앱 쪽에서 다시 검토해야 합니다.

웹 쪽에서 WebView로 보내는 메시지 타입은 `src/shared/config/web-view.ts`의 `MESSAGE_TYPES` 상수로 고정합니다. 현재 정의된 타입은 `AUTH_SUCCESS`, `AUTH_ERROR`, `OPEN_EXTERNAL_BROWSER`, `PICK_IMAGES`, `IMAGES_SELECTED`입니다.
