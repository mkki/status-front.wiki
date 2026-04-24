### 코어 프레임워크 및 언어

- **react**: 컴포넌트 기반 UI 구성 및 풍부한 생태계
- **vite**: 빠른 dev 서버 부팅과 HMR, 간결한 설정
- **typescript**: 타입 안정성 확보
- **expo (앱 저장소 기준)**: 스토어 빌드/배포 러닝 커브 최소화

### 라우팅

- **react-router**: SPA 페이지 전환. 퀘스트 생성 플로우에서 step 단위 URL을 부여해 공유

### 상태 관리

- **zustand**: 퀘스트 생성 플로우처럼 페이지 간 공유되는 일시 상태(선택한 속성, 테마, 퀘스트)를 가볍게 관리
- **tanstack-query**: 서버 상태 캐싱과 invalidation 일원화

### 스타일링

- **SCSS**: 모듈 CSS로 지역 스코프 적용. 별도의 런타임 오버헤드가 없어 웹뷰 환경에 유리

### 데이터 시각화 및 유틸리티

- **react-chartjs-2**: Radar 차트 기반 육각형 능력치 시각화
- **react-day-picker**: 퀘스트 일정 선택 UI
- **date-fns**: 함수형 date 유틸
- **zod**: 폼 입력 스키마 검증

### 개발 도구

- **msw**: 백엔드 구현 전 개발, 테스트에 활용
- **storybook**: 공통 UI 컴포넌트 독립 문서화 및 시각 회귀 검증

### CI/CD

- **vercel**: 웹 빌드 자동 배포
- **github actions**: Storybook 배포 자동화
