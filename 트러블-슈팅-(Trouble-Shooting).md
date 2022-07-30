> 개발하면서 있었던 이슈와 고민해서 해결한 방법을 기록합니다.

## 1. useEffect
* 문제 상황
  * useEffect의 의존성 배열을 사용하여 해당 변수가 변할 때만 렌더링을 시키려고 할 때, useEffect 특성상 마운트될 때도 실행이 되어 문제가 발생하였습니다.
  * 해당 코드에서 마운트될 때 토큰 유효성을 검증하고, 상태가 변하면 그에 맞게 페이지 이동을 기대했습니다.
  * 그러나, 밑에 있는 useEffect가 마운트될 때에도 실행이 되어 Welcome 페이지를 거치고 피드 페이지로 이동하는 문제가 발생하였습니다.
```javascript
const [isTokenValid, setIsTokenValid] = useState(false);

// 마운트 될 때 토큰 유효성 검증 + 유효성 상태 변경
useEffect(() => {
    (async function checkTokenAvailable() {
      try {
        const accessToken = localStorage.getItem('accessToken');
        const res = await axios.get('https://mandarin.api.weniv.co.kr/user/checktoken', {
          headers: {
            Authorization: `Bearer ${accessToken}`,
          },
        });
        (await res.data.isValid) && setIsTokenValid((state) => !state);
      } catch (error) {
        console.log(error);
      }
    })();
 }, []);

// 토큰 유효 상태가 변하면 상태에 맞게 페이지 이동
useEffect(() => {
  setTimeout(() => {
    if (localStorage.getItem('accessToken') && isTokenValid) {
      history.push('/home-empty');
    } else {
      history.push('/welcome');
    }
  }, 2000);
}, [isTokenValid]);
```
* 해결 방법
  * 따라서, useEffect가 오직 의존성 배열 내부의 상태가 변할때만 실행되도록 코드를 수정했습니다.
```javascript
const mount = useRef();

  const [isTokenValid, setIsTokenValid] = useState(false);

  useEffect(() => {
    (async function checkTokenAvailable() {
      try {
        const accessToken = localStorage.getItem('accessToken');
        const res = await axios.get('https://mandarin.api.weniv.co.kr/user/checktoken', {
          headers: {
            Authorization: `Bearer ${accessToken}`,
          },
        });
        (await res.data.isValid) && setIsTokenValid((state) => !state);
      } catch (error) {
        console.log(error);
        setTimeout(() => {
          history.push('/welcome');
        }, 2000);
      }
    })();
  }, []);

  useEffect(() => {
    if (!mount.current) {
      mount.current = true;
    } else {
      setTimeout(() => {
        if (localStorage.getItem('accessToken') && isTokenValid) {
          history.push('/home-empty');
        }
      }, 2000);
    }
  }, [isTokenValid]);
```

## 2. setState 함수의 비동기 처리 방식
* 문제 상황
  * 아이디, 비밀번호 Input 태그 안에 모두 값이 들어가야 버튼을 활성화시키는 기능을 구현 도중에 문제가 발생했습니다.
  * 다음과 같은 코드에서 setState 함수가 비동기적으로 실행이 되어서 동작이 한 단계씩 밀리는 문제가 생겼습니다.
  * 아이디에 값을 입력하고, 비밀번호에 2글자를 입력해야 버튼이 활성화되는 문제가 발생했습니다.
```javascript
const [id, setId] = useState('');
const [password, setPassword] = useState('');
const [isEmpty, setIsEmpty] = useState(true);

// ID, PW 동적으로 업데이트
const onHandleUserId = (e) => {
  setId(e.target.value);
};

const onHandleUserPassword = (e) => {
  setPassword(e.target.value);
};

if (id && password) {
  setIsEmpty(false);
} else {
  setIsEmpty(true);
}
```
* 해결 방법
  * 따라서, useEffect를 이용하여 id, password가 변할때만 작동하도록 구현하였습니다.
```javascript
useEffect(() => {
  if (id && password) {
    setIsEmpty(false);
  } else {
    setIsEmpty(true);
  }
}, [id, password]);
```

## 3. Redux-persist
* 문제 상황
  * Redux Store에서 유저정보를 관리하는데, 새로고침 시 전역으로 관리하고 있는 상태 데이터가 초기화되는 문제가 발생하였습니다.
* 해결 방법
  * Redux Store와 로컬 스토리지를 연결해주는 Redux-persist 라이브러리를 도입하여 이를 방지했습니다.
```javascript
// src/store/index.js

import { combineReducers } from 'redux';
import { persistReducer } from 'redux-persist';
import storage from 'redux-persist/lib/storage';
import UserInfoReducer from './UserInfo';
import PostInfoReducer from './PostInfo';
import OtherUserInfoReducer from './OtherUserInfo';
import ProductInfoReducer from './ProductInfo';

const persistConfig = {
  key: 'UserInfo',
  storage,
  whitelist: ['UserInfoReducer', 'PostInfoReducer', 'OtherUserInfoReducer', 'ProductInfoReducer'],
};

const rootReducer = combineReducers({
  UserInfoReducer,
  PostInfoReducer,
  OtherUserInfoReducer,
  ProductInfoReducer,
});

export default persistReducer(persistConfig, rootReducer);
```
```javascript
// src/index.js
const root = ReactDOM.createRoot(document.getElementById('root'));

const store = createStore(rootReducer);
const persistor = persistStore(store);

root.render(
  <Provider store={store}>
    <PersistGate loading={null} persistor={persistor}>
      <App />
    </PersistGate>
  </Provider>
);
```

## 4. UX (사용자 경험)
* 문제 상황
  * 서버와의 통신을 통해서 데이터를 받은 뒤에 화면에 렌더링을 하기 때문에 사용자 경험 측면에서 나쁜 문제가 발생했습니다.
* 해결 방법
  * 당장 렌더링 최적화에 대한 공부는 늦었다고 생각해서 로딩 중일때 사용자에게 알리는 컴포넌트를 만들어 사이에 렌더링했습니다.
  * 렌더링 최적화에 대한 공부를 진행하여 추후에 리팩토링 예정입니다.