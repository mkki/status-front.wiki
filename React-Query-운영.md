# React Query 운영

## 상태

Review

## 상황

React Query를 도입하는 과정에서 공통 로딩/에러 처리, 쿼리 실행 구조, queryKey 관리, 선언적 로딩 같은 운영 이슈를 정리할 필요가 있었습니다. 초기에는 각 페이지마다 로딩과 에러 상태를 서로 다른 방식으로 다루고 있었고, 쿼리 키도 파일별로 흩어져 있어 invalidate가 누락되는 사례가 반복되었기 때문에 공통 규칙을 맞춰두는 작업이 필요했습니다.

## 검토한 옵션

- 공통 로딩/에러:
  - 커스텀 훅으로 로딩/에러 상태를 감싸는 방식.
  - Suspense와 ErrorBoundary를 활용한 선언적 방식.
- 구조 분리:
  - entity별로 API 호출은 repository 계층, react-query 커스텀 훅은 service 계층으로 분리.
  - queryKey와 mutation을 service 계층에서 함께 관리.
- queryKey 관리:
  - 문자열 기반 하드코딩: 간단하지만 invalidate 실수 가능성이 높음.
  - Query Key Factory: 키를 함수로 생성해 중앙화.
- 로딩 UX:
  - `isLoading`, `isFetching`, `isRefetching`를 구분 노출.
  - `useSuspenseQuery`를 통해 선언적 로딩 표현.

## 현재 기준

**규칙**

- 순수 fetch 함수는 `src/shared/api/{entity}.ts`에, react-query 훅은 `entities|features|pages/*/api/` 아래에 분리합니다. 컴포넌트에서 `useQuery`/`useMutation`을 직접 호출하지 않고 모두 커스텀 훅을 거칩니다
- 훅 네이밍은 `use-get-*`, `use-post-*`, `use-patch-*`, `use-delete-*`로 한 훅당 한 파일입니다
- `QueryClient` 기본값: `throwOnError: true`, `retry: false`, `refetchOnWindowFocus: false`, `staleTime: 60s`, `gcTime: 5m`
- 공통 로딩/에러는 `RootLayout`의 `ErrorBoundary` + `Suspense` 래핑으로 수렴합니다
- queryKey는 훅 안에서 인라인 배열로 선언합니다. 도메인 이름을 앞, 파라미터를 뒤에 두는 관례를 따릅니다 (예: `['quest', 'main-quests', attributes, theme]`)

**아직 굳지 않은 지점**

queryKey 중복이 있습니다. 같은 자원이 `['quest', 'me']`와 `['main-quest', 'user']`로 겹쳐 들어가 invalidate 시점에 두 키를 모두 호출해야 하는 경우가 생깁니다. `use-post-user-sub-quest-log.ts`가 여덟 개의 `invalidateQueries`를 나란히 부르는 흐름이 대표적입니다.

실제 데이터 훅은 전부 `useQuery`이고 `useSuspenseQuery`는 한 곳도 쓰지 않아, 최상위 `Suspense`의 이점이 실질적으로는 라우트 코드 스플릿 로딩에만 걸립니다. 페이지 안쪽 데이터 로딩은 여전히 `isLoading`, `isRefetching`, `isPending`을 컴포넌트에서 분기하는 방식이 주류이고 (`private-layout.tsx`, `step-main-quest-page.tsx`, `step-theme-page.tsx`), 리롤처럼 부분 갱신이 필요한 지점은 `isPending`과 `isLoading`을 `||`로 합쳐 쓰는 패턴을 따릅니다.

## 남은 질문

- `useSuspenseQuery`로 일괄 전환할지, 아니면 페이지 진입 쿼리만 Suspense로 돌리고 부분 갱신은 `useQuery`를 유지할지에 대한 기준선.
- queryKey 인라인 하드코딩을 Factory로 옮길 시점과 마이그레이션 단위 (entity별인지, 일괄인지).
- 같은 자원을 가리키는 `['quest', 'me']`와 `['main-quest', 'user']`처럼 겹치는 키를 정리하는 방향.
- mutation의 `onSuccess` 안에서 invalidate 대상이 많아지는 문제를 훅 단위 헬퍼로 묶을지, Factory 도입과 함께 해결할지.
