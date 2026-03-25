# React 공식문서 스터디

> 작성일자 : 2026.02.15

멋쟁이 사자처럼 14기 스터디 1주차 내용인 'React 공식문서 스터디'에 관한 내용을 작성했다.
TIL 작성 시점, React 공식문서의 ver은 v19.2이다.
작성한것은 JS 기반의 React 내용이다. (TypeScript가 아님.)
공식문서의 reference 탭의 내용중, hooks의 내용만을 공부했다.
참고 자료
React reference -> 한글 버전

---

## 1. Hooks

Hook은 컴포넌트의 최상위 레벨이나, 직접만든 Hook에서만 호출 가능하다. 반복문이나, 조건문 안에서는 호출할 수 없다.
1.1 useState
컴포넌트의 최상위 레벨에서 useState를 호출하여 state 변수를 선언한다.

```js

import { useState } from "react";

function MyComponent() {
const [state, setState] = useState(initialState);
// [변수명, set변수명]의 형태로 선언.
}
initialState : state의 초기 값이다. 어떤 유형의 값이던 지정가능하다.
```

StrictMode에서, React는 초기화 함수를 두번 호출한다. 이는 개발 환경 전용 동작이며, 호출 중 하나의 결과는 무시된다.(일반적으로)

useState가 반환하는 set 함수를 사용하면 state를 다른 값으로 업데이트하고 리렌더링을 촉발한다.

React는 업데이터 함수(set...)를 대기열에 넣고 컴포넌트를 리렌더링 한다. -_ set...함수는 반환값이 없다._

Point
set 함수는 다음 렌더링에 대한 state 변수만 업데이트한다. 이 상황에서, set 함수를 호출해도 실행 중인 코드의 state는 변경되지 않는다.

```js
function handleClick() {
  console.log(count); // 0

  setCount(count + 1); // 1로 리렌더링 요청합니다.
  console.log(count); // 0

  setTimeout(() => {
    console.log(count); // 0
  }, 5000);
}
```

state를 업데이트하면 새로운 state 값으로 다른 렌더링을 요청하지만 이미 실행 중인 이벤트 핸들러의 count 변수에는 영향을 미치지 않는다.

```js
const nextCount = count + 1;
setCount(nextCount);

console.log(count); // 0
console.log(nextCount); // 1
```

업데이트 된 값을 사용해야 할 때에는, set 함수에 전달하기 전에 변수에 저장해서 사용해야 한다.
이전 state를 기반으로 state 업데이트 하기
계산이 끝난 state에 이어서 또다른 계산을 하기 위해서는, 업데이터 함수를 이용해서 계산해야 한다.
이와 관련해서는 스냅샷으로서의 State를 참고

```js
// 틀린 예시
function handleClick() {
  setAge(age + 1); // setAge(42 + 1)
  setAge(age + 1); // setAge(42 + 1)
  setAge(age + 1); // setAge(42 + 1)
}
// 올바른 예시
function handleClick() {
  setAge((a) => a + 1); // setAge(42 => 43)
  setAge((a) => a + 1); // setAge(43 => 44)
  setAge((a) => a + 1); // setAge(44 => 45)
}
```

... 계속하여 작성
