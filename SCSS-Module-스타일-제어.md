# SCSS Module 스타일 제어

## 상태

Accepted

## 상황

합성 컴포넌트 구조에서 `<Dialog.Actions>` 내부의 `<Button>` 레이아웃을 부모 Dialog 쪽에서 제어해야 하는 상황이 자주 발생합니다. Dialog는 좌우로 나란히 놓인 버튼을 절반씩 나눠 쓰도록 강제하고 싶은데, Button 자체는 `width: 100%`로 동작하는 공용 컴포넌트라 Button의 variant를 늘려 해결하기에는 책임 범위가 어긋납니다.

SCSS Module은 빌드 시점에 클래스명을 해시로 변환해 캡슐화하기 때문에, Dialog 쪽 모듈에서 Button의 내부 해시 클래스명(`common-button`, `primary` 등)을 직접 겨냥할 수 없습니다. 아래 선택지를 검토했습니다.

- `:global`로 Button의 클래스명을 뚫는 방식: 캡슐화 이점이 사라지고 다른 문맥에서 렌더링된 Button까지 영향을 받을 위험이 있음
- Button에 Dialog 전용 variant를 추가하는 방식: Dialog 레이아웃 책임이 Button으로 번져 공용 컴포넌트의 역할이 흐려짐
- 별도 래퍼 컴포넌트(예: `DialogButton`)를 두는 방식: 사용처가 Button과 DialogButton을 구분해서 골라 써야 하고 사용 규약이 늘어남

## 결정

Dialog 쪽 SCSS Module에서 자식의 네이티브 요소(`button`)를 하위 선택자로 겨냥합니다. `Button` 컴포넌트가 최종적으로 렌더링하는 `<button>` 태그는 해시 대상이 아니므로 부모 스코프에서도 안전하게 선택할 수 있습니다.

```scss
// src/shared/ui/dialog/dialog.module.scss
.dialog-actions {
    display: flex;
    gap: 8px;
    margin-top: 24px;

    button {
        flex: 1 1 auto;
        width: 50%;
        min-width: 0;
    }
}
```

```tsx
// src/shared/ui/dialog/dialog.tsx
const DialogActions = ({ children }: { children: React.ReactNode }) => {
  return <div className={cx('dialog-actions')}>{children}</div>;
};
```

사용처에서는 Button을 그대로 배치합니다.

```tsx
<Dialog>
  <Dialog.Actions>
    <Button variant="primary" onClick={onClose}>취소</Button>
    <Button variant="secondary" onClick={onConfirm}>포기하기</Button>
  </Dialog.Actions>
</Dialog>
```

레이아웃 관련 오버라이드(`flex`, `width: 50%`)만 부모가 가져가고, 시각 스타일(색상, 테두리, 비활성 상태 등)은 Button variant가 그대로 책임집니다.

보조 수단으로 컴포넌트 단위의 영향 범위를 넓혀야 할 때는 `className` prop을 열어 두는 방식을 씁니다. `BottomSheet`가 컨테이너 자체에 `className`을 받아 페이지별 크기와 여백을 조정할 수 있게 한 사례가 이에 해당합니다.

```tsx
// src/shared/ui/bottom-sheet/bottom-sheet.tsx
<div
  ref={bottomSheetRef}
  role="dialog"
  aria-modal="true"
  className={cx('bottom-sheet', className)}
>
```

`:global`은 외부 라이브러리 마크업처럼 해시를 우회할 수 없는 경우에만 제한적으로 사용합니다. 실제로 레포에서 `:global`은 `react-day-picker`의 `.rdp-*` 클래스를 겨냥하는 `src/pages/quest-creation/step-schedule-page.module.scss` 한 곳에만 쓰고 있습니다.

## 결과

- Dialog 합성 컴포넌트를 쓰는 모든 사용처에서 별도 래퍼 없이 공용 `Button`을 그대로 쓸 수 있습니다. `src/features/auth/ui/sign-out-dialog`, `src/features/auth/ui/withdrawal-dialog`, `src/pages/quest-detail/ui/quest-give-up-dialog`, `src/pages/quest-detail/ui/main-quest-reward-dialog`, `src/pages/quest-detail/ui/sub-quest-reward-dialog`가 같은 패턴으로 맞춰져 있습니다.
- Button은 `width: 100%` 기본 동작만 유지하면 되고, Dialog 전용 레이아웃 variant를 따로 추가할 필요가 없습니다.
- 하위 선택자가 `button` 태그를 고정적으로 겨냥하기 때문에, Dialog.Actions 내부의 자식이 `<button>`을 렌더링하는 컴포넌트라는 암묵적 계약이 생깁니다. 나중에 링크(`<a>`)를 Actions 영역에 섞어 쓰려면 선택자를 확장하거나 구조를 재검토해야 합니다.
- BottomSheet처럼 시각 스타일까지 페이지마다 달라야 하는 컨테이너는 `className` prop을 열어 외부에서 덮어쓰도록 허용합니다. 합성 컴포넌트와 className 전달을 상황에 따라 구분해서 씁니다.
- `:global` 남용을 피하므로 SCSS Module의 캡슐화 의도가 유지되고, 스타일 출처를 파일 단위로 추적하기 쉽습니다.
