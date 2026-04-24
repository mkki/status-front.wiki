## Architecture & Structure

상태창은 프론트엔드는 웹뷰 기반 [앱(React Native) 저장소](https://github.com/mkki/status-app)와 [웹(React) 저장소](https://github.com/mkki/status-front)로 구성되어 있습니다.

### Why Webview

- 웹에서도 단독 실행 가능
- 스토어 배포 없이 빠른 수정 가능
- React Native 학습 부담 최소화

### WebView Bridge

네이티브 기능을 웹에서 호출할 수 있도록 양방향 메시지 브릿지를 설계했습니다.

웹과 앱이 공유하는 코드가 이 브릿지에서 사용되는 일부 타입 정의에 한정되어 있어, 모노레포의 이점보다 관리 비용이 크다고 판단해 멀티레포로 구성했습니다.

#### 메시지 프로토콜

단일 JSON 포맷(`{ type, data }`)으로 통신하고, 타입은 전역 상수로 고정합니다.

```ts
// src/shared/config/web-view.ts
export const MESSAGE_TYPES = {
  AUTH_SUCCESS: 'AUTH_SUCCESS',
  AUTH_ERROR: 'AUTH_ERROR',
  OPEN_EXTERNAL_BROWSER: 'OPEN_EXTERNAL_BROWSER',
  PICK_IMAGES: 'PICK_IMAGES',
  IMAGES_SELECTED: 'IMAGES_SELECTED',
} as const;
```

### Project Structure

초기에는 팀원들이 모두 익숙한 역할 기반 구조 시작하였으나, 리팩토링 과정에서 **Feature-Sliced Design(FSD)** 구조로 전환했습니다.

> FSD는 프론트엔드 애플리케이션의 코드를 구조화하기 위한 아키텍처 방법론입니다.
> 이 방법론의 목적은 요구사항이 바뀌어도 코드 구조가 무너지지 않고, 새 기능을 쉽게 추가할 수 있는 프로젝트를 만드는 것입니다.
> FSD는 코드를 얼마나 많은 책임을 가지는지와 다른 모듈에 얼마나 의존하는지에 따라 계층화합니다.
>
> https://feature-sliced.design/docs/get-started/overview

### Why FSD

1. **레이어별 분리**: 각 레이어는 명확한 책임과 역할을 가짐
2. **단방향 의존성**: 상위 레이어는 하위 레이어만 참조 가능
3. **높은 응집도, 낮은 결합도**: 기능별로 독립적으로 개발 및 테스트 가능


### Folder Structure

```bash
src/
├── app/          # 앱 초기화, 라우터, 프로바이더, 전역 스타일
├── entities/     # 비즈니스 엔티티
├── features/     # 비즈니스 기능
├── pages/        # 페이지 컴포넌트
├── widgets/      # 독립적 UI 블록
├── shared/       # 공유 유틸리티, UI 컴포넌트, API 클라이언트
└── assets/       # 정적 리소스
```

### 전환 배경과 검토 고민

역할 기반 구조에서 FSD로 전환하기까지 다음과 같은 점을 검토했습니다.

**FSD 적합성**

FSD는 도메인 경계가 명확하고 feature 독립성이 높은 프로젝트에 적합합니다.

- 잘 맞는 케이스: 쇼핑몰, 뉴스피드, 투두처럼 feature 단위 경계가 뚜렷한 서비스
- 잘 맞지 않는 케이스: 대시보드, 협업툴처럼 도메인 경계가 흐리고 feature 간 공유가 많은 서비스

**운영하며 남은 고민**

- Barrel 파일: 빌드 퍼포먼스와 순환 의존 탐지에 불리해 제거 방향으로 운영 중. 현재 `src/` 전역에서 `index.ts` 재노출은 `src/app/mocks/index.ts` 한 건만 남음
- Entities 간 cross-import: FSD 규칙대로 금지. `src/entities/**`에서 `@/entities/` 상호 참조 사용처 없음
- API 요청/응답 타입 배치: entity 내부와 feature 내부 `model/`에 분산 배치. 공용 요청 설정은 `src/shared/api/`
- Fetch 함수와 query/mutation 분리: 순수 fetch는 `src/shared/api/{entity}.ts`로 모으고, react-query 훅은 `entities`, `features`, `pages` 하위 `api/` 폴더에서 호출하는 절충 형태

**대안으로 검토한 구조**

- 계층형 아키텍처: DTO 타입은 API 레이어, 도메인 타입은 Service 레이어로 분리
- DDD: API 레이어, 인프라 레이어, Application Service 레이어로 세분화

대안들은 MVP 단계에서 오버엔지니어링 리스크가 커 보여 FSD 기반에서 필요한 요소만 흡수하는 방향으로 진행합니다.
