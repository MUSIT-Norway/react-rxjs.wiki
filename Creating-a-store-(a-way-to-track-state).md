# Creating a store in react-rxjs

Content:

1. How React+Redux works
2. How React+RxJS works


### 1. How Redux works

In react-redux, you will usually have three parts for tracking and updating application state:

1. Action creator(s)
2. Reducer(s)
3. Mapping code on the component

For ex: 

#### 1. actions.js:
```
export const SET_STUFF_ID = 'app/name/space/SET_STUFF_ID';

export const setStuffId = (stuffId: number) => {
  return {
    type: SET_STUFF_ID,
    stuffId
  };
};
```
#### 2. reducer.js:
```
import { SET_STUFF_ID } from './actions.js';

export default (state = {}, action = {}) => {
  switch(action.type) {
    case SET_STUFF_ID:
      return {
        ...state,
        stuffId: action.stuffId
      };
    default:
      return state;
  }
}
```
#### 3. Mapping code on the component:
```
import { setStuffId } from './actions.js';
import { connect } from 'react-redux';

class SomeComponent {}

const mapStateToProps = (state) => ({
  stuffId: state.stuffReducer.stuffId
});

const mapDispatchToProps = (dispatch) => ({
  setStuffId
});

export default connect(mapStateToProps, mapDispatchToProps)(SomeComponent);
```

Some developers combine the first two parts, but they are mutual unaware of each other, and should be.

However, there is not guarantee that the switch case matches the action types correctly. It is also easy to make mistakes and mutate the state.

### In this library, we create an RxJS stream in the following way:

stuffStore.js:
```
import { createAction, createStore } from 'react-rxjs/dist/RxStore';

export const setStuffId$ = createAction('setStuffId$');

const reducer$ = setStuffId$.map((stuffId) => (state) => ({...state, stuffId}));

export default createStore('stuffStore', reducer$, Observable.of({ stuffId: null}));
```

We map stuffStore like this:

```
import stuffStore$, { setStuffId$ } from './stuffStore.js';
import inject from 'react-rxjs/dist/RxInject';

const StuffComponent = (props) => (
  <div>
     <h1>StuffId</h1>
     <span>{props.stuffStore.stuffId}</span>
  </div>
);

const data = {
  stuffStore$
};

const commands = {
  setStuffId$
};

export default inject(data, commands)(StuffComponent);
```