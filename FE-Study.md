<details markdown="1">
<summary>Redux</summary>

## Core Concepts

### Action

- 상태가 어떻게 바뀔 것인지 정의해놓은 자바스크립트 객체
- `dispatch`함수에 인자로 전달되며 store에 어떤 상태변화가 생길 것인지 알려주는 역할을 한다.
- Action은 반드시 `type` 프로퍼티를 가지고 있어야 한다.

```js
{ type: 'ADD_TODO', text: 'Go to swimming pool' }
{ type: 'TOGGLE_TODO', index: 1 }
{ type: 'SET_VISIBILITY_FILTER', filter: 'SHOW_ALL' }
```

#### Action Creator

- action을 생성하는 함수

  ```js
  function addTodo(text) {
    return {
      type: ADD_TODO,
      text
    }
  }
  ```

- 전통적인 Flux architecture에서는 action creator가 호출되면 action을 생성함과 동시에 dispatch 함수를 호출하는 경우가 많았다.

  ```js
  function addTodoWithDispatch(text) {
    const action = {
      type: ADD_TODO,
      text
    }
    dispatch(action)
  }
  ```

- Redux에서는 위와 동일한 작업을 아래와 같이 구현한다.

  - Type 1

    ```js
    dispatch(addTodo(text))
    dispatch(completeTodo(index))
    ```

  - Type 2 - Bound action creator 생성

    ```js
    const boundAddTodo = text => dispatch(addTodo(text))
    const boundCompleteTodo = index => dispatch(completeTodo(index))
    
    boundAddTodo(text)
    boundCompleteTodo(index)
    ```

- `dispatch`함수는 Redux의 `store.dispatch()`나 react-redux의 `connect()`로 호출할 수 있다.

- Action creator를 사용해서 비동기 제어나 side-effect를 동반하는 작업을 수행할 수 있다. (참고 - [Advanced Tutorial](https://redux.js.org/advanced/advanced-tutorial))

<br />  

### Reducer

```
(previousState, action) => nextState
```

- (previous) state와 action을 인자로 받아서 새로운 상태를 반환하는 **순수함수**
- store에 전달된 action에 의해 상태가 어떻게 바뀔지를 정한다.
- Reducer 내부에서 절대 해서는 안되는 작업은 다음과 같이 3가지가 있다.
  - state를 직접적으로 수정하는 일
    > Mutate its arguments
  - API 호출이나 Routing과 같이 side effect가 있는 일
    > Perform side effects like API calls and routing transitions
  - `Date.now()` 나 `Math.random()` 같이 순수함수가 아닌 함수를 호출하는 일
    > Call non-pure functions, e.g. `Date.now()` or `Math.random()`

<br />

**Given the same arguments, it should calculate the next state and return it. <br />No surprises. No side effects. No API calls. No mutations. Just a calculation.**

<br />

```js
import { combineReducers, createStore } from 'redux'

function visibilityFilter(state = 'SHOW_ALL', action) {
  if (action.type === 'SET_VISIBILITY_FILTER') {
    return action.filter
  } else {
    return state
  }
}

function todos(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([{ text: action.text, completed: false }])
    case 'TOGGLE_TODO':
      return state.map((todo, index) =>
        action.index === index
          ? { text: todo.text, completed: !todo.completed }
          : todo
      )
    default:
      return state
  }
}

const reducer = combineReducers({ visibilityFilter, todos })
const store = createStore(reducer)
```

- Reducer라는 이름의 유래
  - ` Array.prototype.reduce(reducer, [initialValue])`에서 따온 것.
  - `reduce()`가 배열의 값을 특정 데이터로 변환하여 반환하는 것처럼, Reducer는 이전 상태값을 인자로 받아서 새로운 '최종 ' store 데이터를 반환한다.
- [store.combineReducers](https://redux.js.org/api/combinereducers#combinereducersreducers) : 여러 개의 reducer를 프로퍼티로 가지는 객체를 인자로 받아서 하나의 root reducer를 반환한다.

<br />

## Three Principles

### Single Source of Truth

Global state는 single store 내의 object tree에 저장된다. 

### State is read-only

state를 바꿀 수 있는 유일한 방법은 action(상태가 어떻게 바뀔건지 명시한 자바스크립트 객체)을 내보내는 것 뿐이다.

### Changes are made with pure functions

action에 의해 state tree가 어떻게 바뀔건지 구체화 하기 위해서는 순수함수인 reducer가 있어야 한다.

</details>

<details markdown="1">
<summary>React-Redux</summary>

</details>

<details markdown="1">
<summary>Redux Middleware</summary>

</details>