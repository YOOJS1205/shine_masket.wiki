> 개발하면서 있었던 이슈와 고민해서 해결한 방법을 기록합니다.

## 1. useEffect
* useEffect의 의존성 배열을 사용하여 해당 변수가 변할 때만 렌더링을 시키려고 할 때, useEffect 특성상 마운트될 때도 실행이 되어 문제가 발생하였습니다.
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
* 해당 코드에서 마운트될 때 토큰 유효성을 검증하고, 상태가 변하면 그에 맞게 페이지 이동을 기대했습니다. 
* 그러나, 밑에 있는 useEffect가 마운트될 때에도 실행이 되어 Welcome 페이지를 거치고 피드 페이지로 이동하는 문제가 발생하였습니다.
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