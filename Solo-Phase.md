## 기간

2025.08.25 ~ 진행중

## 개요

팀 해체 이후 조직 레포를 아카이브하고 개인 레포로 이관해 혼자 이어가는 단계입니다. 웹 프론트엔드와 서버 작업을 모두 담당하며 새 기능 추가보다는 기술 부채 정리와 구조 개편에 비중을 두고 있습니다.

## 주요 작업

### FSD 아키텍처 전환

FSD 선택 배경과 폴더 구조는 [[Architecture & Structure]] 문서를 참고합니다.

- 기존 역할 기반 구조를 Feature-Sliced Design으로 재편
- `app / entities / features / pages / widgets / shared` 6개 레이어로 재분류
- 상위 레이어가 하위 레이어만 참조하도록 단방향 의존성 적용
- 폴더와 파일명을 kebab-case로 통일

### 코드 품질 도구 도입

- stylelint 적용과 stylelint-prettier 연동으로 SCSS 작성 규약 자동화
- eslint-plugin-jsx-a11y 도입 후 웹 접근성 이슈 일괄 정리
- lint-staged에 tsc 추가해 커밋 시점 타입 에러 차단

### 페이지 단위 코드 정리

FSD 전환 이후 페이지 레벨 후속 정리 작업입니다.

- 퀘스트, 히스토리, 상태창, 프로필 페이지 내부 정리
- 상태창 페이지의 헤더와 티어 정보 Bottom Sheet 분리 리팩토링
- 히스토리 UI 폴더 depth 평탄화

### API 계약과 에러 처리 정리

- API 응답 스펙 표준화: `data` 필드 필수화, 에러 코드를 `code`로 통일
- HTTP 에러가 React Query까지 일관되게 throw 되도록 api-client 수정
- vite proxy 설정 제거, URL 환경 변수 기반으로 전환

### 공통 UI 개선

- `useOutsideClick` 훅 개선으로 Bottom Sheet와 드롭다운 닫힘 이벤트 정리
- Bottom Sheet dimmed 컬러 등 디자인 피드백 반영

## 서버 작업

프론트엔드와 병행해 서버([status-server](https://github.com/mkki/status-server)) 작업도 진행했습니다. Spring 기반 백엔드로, 출시 이후 운영 이슈 대응과 배포 환경 정비가 주 내용입니다.

### MS2 스펙 개정 반영

- 퀘스트 생성 API에서 attribute_id 필드 제거. MS2 퀘스트 설정 2.0의 능력치 선택 단계 제거를 서버 쪽에 반영
- quest controller 책임 분리 리팩토링. SRP 기반으로 컨트롤러 분해

### 배포 환경 전환

- Docker 기반 배포에서 OCI VM 직접 배포로 이전
- GitHub Actions 파이프라인 조정: 실행 가능한 JAR만 배포, SCP 경로 수정
- 외부 설정 파일 삭제로 Secret 최신화 적용

### 도메인과 인증 정책 정비

- `devmkki.cloud` 도메인 설정, SameSite 쿠키 정책 개선
- 쿠키 도메인 설정 조정으로 크로스 오리진 인증 이슈 해결
- CORS 설정 정비

### OAuth 로그인 이슈 일괄 해결

- 카카오 로그인 토큰 요청 시 client secret 누락 수정
- OAuth 중복 가입, 재로그인, 재가입 시 unique constraint 에러 해결
- User 엔티티 중복 생성 방지 로직 보강

