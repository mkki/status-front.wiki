## Overview

이 프로젝트는 **Feature-Sliced Design(FSD)** 아키텍처로 구성되어 있습니다.

### FSD Architecture

Feature-Sliced Design(FSD)는 프론트엔드 애플리케이션의 코드를 구조화하기 위한 아키텍처 방법론입니다.
이 방법론의 목적은 요구사항이 바뀌어도 코드 구조가 무너지지 않고, 새 기능을 쉽게 추가할 수 있는 프로젝트를 만드는 것입니다.
FSD는 코드를 얼마나 많은 책임을 가지는지와 다른 모듈에 얼마나 의존하는지에 따라 계층화합니다.

> https://feature-sliced.design/docs/get-started/overview

### 핵심 원칙

1. **레이어별 분리**: 각 레이어는 명확한 책임과 역할을 가짐
2. **단방향 의존성**: 상위 레이어는 하위 레이어만 참조 가능
3. **높은 응집도, 낮은 결합도**: 기능별로 독립적으로 개발 및 테스트 가능

## Directory Structure

```
src/
├── app/          # 앱 초기화, 라우터, 프로바이더, 전역 스타일
├── entities/     # 비즈니스 엔티티
├── features/     # 비즈니스 기능
├── pages/        # 페이지 컴포넌트
├── widgets/      # 독립적 UI 블록
├── shared/       # 공유 유틸리티, UI 컴포넌트, API 클라이언트
└── assets/       # 정적 리소스
```

### 레이어별 상세 설명

