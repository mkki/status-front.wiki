# Modal 외부 클릭

## 상태

Accepted

## 상황

바텀 시트를 열었을 때 바깥 영역을 누르면 닫히도록 해야 했습니다. 바텀 시트는 `createPortal`로 `#modal-root`에 렌더되기 때문에 React 트리의 버블링만으로는 외부 클릭을 잡기 애매했고, 공통 훅으로 분리해 재사용할 구조가 필요했습니다.

또 다른 고민은 내부 클릭 처리였습니다. document 레벨 리스너를 걸어두는 방식이라 바텀 시트 내부의 버튼이나 입력 요소를 눌러도 리스너가 실행되기 때문에, 어떤 기준으로 내부/외부를 구분할지 정해야 했습니다.

## 결정

`src/shared/model/use-outside-click.ts`에 `useOutsideClick` 훅을 두고, 바텀 시트 루트 ref의 `contains(event.target)` 결과로 내부 클릭인지 판별합니다. 내부면 조기 리턴, 외부면 전달받은 콜백을 호출합니다.

```ts
// src/shared/model/use-outside-click.ts
export const useOutsideClick = (
  ref: React.RefObject<HTMLElement | null>,
  callback: () => void
) => {
  useEffect(() => {
    const handleClick = (event: MouseEvent | TouchEvent) => {
      if (!ref.current) return;
      if (!(event.target instanceof Node)) return;
      if (ref.current.contains(event.target)) return;
      callback();
    };

    document.addEventListener('mousedown', handleClick);
    return () => {
      document.removeEventListener('mousedown', handleClick);
    };
  }, [ref, callback]);
};
```

리스너는 `document`의 `mousedown` 이벤트에 붙입니다. `click` 대신 `mousedown`을 쓰는 이유는 클릭 시작 시점에 판정해 드래그 같은 예외 동작이 발생해도 의도에 맞게 닫히도록 하기 위함입니다. `event.target`이 `Node`가 아닌 케이스(일부 브라우저의 합성 이벤트, 특정 DOM 구현)도 조기 반환으로 거릅니다.

`BottomSheet`에서는 루트 `div`의 ref를 이 훅에 넘겨 `onClose`를 외부 클릭 콜백으로 연결합니다.

```tsx
// src/shared/ui/bottom-sheet/bottom-sheet.tsx
const bottomSheetRef = useRef<HTMLDivElement>(null);
useOutsideClick(bottomSheetRef, onClose);
```

Portal로 렌더된 DOM이어도 `ref.current.contains`는 실제 DOM 트리를 따라 판정하므로 Portal 구조와 자연스럽게 맞물립니다. React 트리의 부모-자식 관계가 아니라 실제 DOM 포함 관계를 보기 때문에 별도 예외 처리 없이 동작합니다.

## 이유

내부 요소 이벤트 핸들러마다 `event.stopPropagation()`을 호출해 document 리스너까지 전파되지 않도록 막는 방식을 검토했습니다. 다만 바텀 시트 안의 모든 상호작용 요소에 예외 없이 적용돼야 하고, 내부 컴포넌트가 늘어날수록 누락 위험이 커집니다. 또한 상위로 버블링시키고 싶은 이벤트까지 함께 막아버리기 때문에 보류했습니다.

`contains` 방식은 클릭마다 DOM 트리 탐색 비용이 있지만 바텀 시트 루트부터 타깃까지의 짧은 경로만 훑기 때문에 실제 부하는 무시할 수준입니다.

## 결과

- 바텀 시트 외부 클릭 처리가 `useOutsideClick` 한 곳으로 모여 재사용이 쉽습니다.
- Portal로 분리된 DOM이어도 내부/외부 판정이 일관되게 동작합니다.
- 리스너가 `mousedown` 단계에서 동작하므로, 내부에서 드래그를 시작해 외부로 벗어나는 시나리오를 별도로 만들면 의도치 않은 닫힘이 일어날 수 있습니다. 현재 바텀 시트 스와이프는 `useSwipeToClose`로 따로 다루기 때문에 충돌은 없습니다.
- `Dialog`(`src/shared/ui/dialog/dialog.tsx`)는 외부 클릭으로 닫지 않고 액션 버튼으로만 닫도록 설계돼 있어 이 훅을 사용하지 않습니다. 추후 Dialog에 외부 클릭 닫기를 도입할 때도 같은 훅을 재사용할 수 있습니다.
