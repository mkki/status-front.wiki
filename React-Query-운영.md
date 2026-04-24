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

## 현재 경향

구조 분리는 repository/service라는 명시적 2계층까지는 가지 않고, 순수 fetch 함수와 react-query 훅을 물리적으로 다른 파일에 나눠두는 형태로 정착했습니다. fetch 함수는 `src/shared/api/{entity}.ts`에 모여 있고 (`getUsersMainQuests`, `postUsersSubQuestLog` 등), react-query 훅은 `entities/*/api/`, `features/*/api/`, `pages/*/api/` 아래에 `use-get-*`, `use-post-*`, `use-patch-*`, `use-delete-*` 이름으로 한 훅당 한 파일로 둡니다. 컴포넌트에서 `useQuery`/`useMutation`을 직접 호출하는 사례는 없고 모두 커스텀 훅을 거칩니다.

queryKey는 Query Key Factory를 쓰지 않고 각 훅 안에서 인라인 배열로 선언하고 있습니다. 대체로 `['quest', 'me']`, `['sub-quests', 'user', id]`, `['quest', 'main-quests', attributes, theme]`처럼 도메인 이름을 앞에 두고 뒤에 파라미터를 붙이는 관례는 있으나, 같은 자원이 `['quest', 'me']`와 `['main-quest', 'user']`로 겹쳐 들어가는 사례가 있어 invalidate 시점에 두 키를 모두 호출해야 하는 식의 중복이 생기고 있습니다 (`use-post-user-sub-quest-log.ts`에서 여덟 개의 `invalidateQueries`를 나란히 부르는 흐름이 대표적입니다).

공통 로딩/에러는 `RootLayout`에서 `ErrorBoundary`로 감싸고 그 안쪽을 `Suspense`로 덮는 구조를 깔아두었고, `QueryClient`에는 `throwOnError: true`, `retry: false`, `refetchOnWindowFocus: false`, `staleTime: 60s`, `gcTime: 5m`이 기본값으로 잡혀 있습니다. 다만 실제 데이터 훅은 전부 `useQuery`이고 `useSuspenseQuery`는 아직 한 곳도 쓰지 않고 있어서, Suspense 래퍼의 이점이 실질적으로는 페이지 전환 시 라우트 코드 스플릿 로딩에만 걸립니다. 페이지 안쪽 데이터 로딩은 여전히 `isLoading`, `isRefetching`, `isPending`을 컴포넌트에서 분기하는 방식이 주류이고 (`private-layout.tsx`, `step-main-quest-page.tsx`, `step-theme-page.tsx`), 리롤처럼 부분 갱신이 필요한 지점은 `isPending`과 `isLoading`을 `||`로 합쳐 같이 쓰는 패턴을 따르고 있습니다.

## 남은 질문

- `useSuspenseQuery`로 일괄 전환할지, 아니면 페이지 진입 쿼리만 Suspense로 돌리고 부분 갱신은 `useQuery`를 유지할지에 대한 기준선.
- queryKey 인라인 하드코딩을 Factory로 옮길 시점과 마이그레이션 단위 (entity별인지, 일괄인지).
- 같은 자원을 가리키는 `['quest', 'me']`와 `['main-quest', 'user']`처럼 겹치는 키를 정리하는 방향.
- mutation의 `onSuccess` 안에서 invalidate 대상이 많아지는 문제를 훅 단위 헬퍼로 묶을지, Factory 도입과 함께 해결할지.
