## axios 선택 이유
- JSON 데이터를 자동 변환해준다. (파싱을 추가로 할 필요 없음)
- 요청을 중도에 취소하거 응답시간 초과 등의 다양한 기능이 있다.
- Promise 기반으로 만들어졌기 때문에 데이터 다루기 편리해진다.
- 코드가 훨씬 간결해진다.
- 인스턴스를 생성하여 설정을 쉽게 할 수 있다.
- 인터셉터를 활용하여 요청과 응답을 가로채어 설정할 수 있다.


## axios 인스턴스를 도입하게 된 배경
- baseUrl, headers 등을 axios의 instance로 생성하여 여러곳에서 반복해서 작성할 필요가 없어진다.


## 사용법
1. axios 생성
```
 const instance = axios.create({ baseURL: url, ...options });
  return instance;
};
```
2. axios request 처리
``` js
 instance.interceptors.request.use(
    (config) => {
      config.headers["Authorization"] = localStorage.getItem("Authorization");
      config.headers["RefreshToken"] = localStorage.getItem("refreshToken");
      return config;
    },
    (err) => {
      return Promise.reject(err);
    }
  );
```


3. 다른 파일에서 import로 가져온 후 axios 호출
``` js
import { authInstance } from "../../shared/api";

// ::: 상세페이지 삭제 axios
const deletePostDetail = async (postId) => {
  return await authInstance.delete(`/api/post/${postId}`);
};
```

### 최종코드
api.jsx
``` js
import axios from "axios";

const URI = process.env.REACT_APP_BASE_URI;

// 단순 get요청으로 인증값이 필요없는 경우
const axiosApi = (url, options) => {
  const instance = axios.create({ baseURL: url, ...options });
  return instance;
};

// post, delete등 api요청 시 인증값이 필요한 경우
const axiosAuthApi = (url, options) => {
  // const token = localStorage.getItem("Authorization");
  const instance = axios.create({
    baseURL: url,
    // headers: { Authorization: token },
    ...options,
  });

//요청 성공직전 헤더에 토큰을 담는다.
  instance.interceptors.request.use(
    (config) => {
      config.headers["Authorization"] = localStorage.getItem("Authorization");
      config.headers["RefreshToken"] = localStorage.getItem("refreshToken");
      return config;
    },
    (err) => {
      return Promise.reject(err);
    }
  );

  return instance;
};


export const instance = axiosApi(URI);
export const authInstance = axiosAuthApi(URI);
```

