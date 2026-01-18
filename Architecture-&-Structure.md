## Architecture & Structure

상태창은 프론트엔드는 웹뷰 기반 [앱(React Native) 저장소](https://github.com/mkki/status-app)와 [웹(React) 저장소](https://github.com/mkki/status-front)로 구성되어 있습니다.

### Why Webview

- 웹에서도 단독 실행 가능
- 스토어 배포 없이 빠른 수정 가능
- React Native 학습 부담 최소화

### Why Multirepo

웹과 앱에서 공유되는 코드는 브릿지에서 사용되는 일부 타입 정의에 한정되어 있습니다.
모노레포의 이점보다 단점이 크다고 판단되어 멀티레포로 구성했습니다.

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
