# HTTP Client

Fetch API를 wrapping한 HTTP Client 가이드

## 라이브러리를 사용하지 않은 이유

- MVP로 진행하는 현 프로젝트에서 추가적인 학습 없이 빠르게 사용 가능함
- 구현할 기능이 Fetch API만으로 충분함

## 설정

### 환경 변수 설정

`VITE_API_URL` 환경 변수를 사용하여 기본 URL을 설정

```bash
# .env 파일
VITE_API_URL=https://api.example.com
```

## 기본 사용법

타입 지정이 필수

### GET 요청

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

// 타입 미지정으로 에러
const users = await api.get('/users');

// 정상 동작
const users = await api.get<User[]>('/users');

// 쿼리 파라미터와 함께 GET 요청
const userById = await api.get<User>('/users/123');

// 헤더 옵션과 함께 GET 요청
const data = await api.get<User[]>('/users', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
```

### POST 요청

```typescript
// 기본 POST 요청
const newUser = {
  name: 'John Doe',
  email: 'john@example.com'
};

const createdUser = await api.post<User>('/users', newUser);

// 헤더와 함께 POST 요청
const result = await api.post<User>('/users', newUser, {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});

// 파일 업로드 (FormData)
const formData = new FormData();
formData.append('file', file);

const uploadResult = await api.post<{url: string}>('/upload', formData, {
  headers: {
    // Content-Type을 설정하지 않으면 브라우저가 자동으로 설정
  }
});
```

### PUT 요청

```typescript
// 전체 리소스 업데이트
const updatedUser = {
  id: 123,
  name: 'Jane Doe',
  email: 'jane@example.com'
};

const result = await api.put<User>('/users/123', updatedUser);
```

### PATCH 요청

```typescript
// 부분 업데이트
const partialUpdate = {
  name: 'Updated Name'
};

const result = await api.patch<User>('/users/123', partialUpdate);
```

### DELETE 요청

```typescript
// 리소스 삭제
await api.delete('/users/123');

// 응답 데이터가 있는 경우
const deleteResult = await api.delete<{message: string}>('/users/123');
```

### 쿼리 파라미터 (params) 사용

```typescript
// 기본 params 사용
const users = await api.get<User[]>('/users', {
  params: {
    page: '1',
    limit: '10'
  }
});
// 요청 URL: /users?page=1&limit=10

// 여러 파라미터 사용
const searchResult = await api.get<User[]>('/users', {
  params: {
    search: 'john',
    status: 'active',
    sort: 'created_at',
    order: 'desc'
  }
});
// 요청 URL: /users?search=john&status=active&sort=created_at&order=desc

// POST 요청에서 params 사용
const result = await api.post<User>('/users', newUser, {
  params: {
    notify: 'true'
  }
});
// 요청 URL: /users?notify=true

// PUT 요청에서 params 사용
const updatedUser = await api.put<User>('/users/123', userData, {
  params: {
    version: '2'
  }
});
// 요청 URL: /users/123?version=2

// PATCH 요청에서 params 사용
const patchedUser = await api.patch<User>('/users/123', partialData, {
  params: {
    fields: 'name,email'
  }
});
// 요청 URL: /users/123?fields=name,email

// DELETE 요청에서 params 사용
await api.delete('/users/123', {
  params: {
    force: 'true'
  }
});
// 요청 URL: /users/123?force=true

// params와 헤더 함께 사용
const data = await api.get<User[]>('/users', {
  params: {
    page: '1',
    limit: '20'
  },
  headers: {
    'Authorization': `Bearer ${token}`,
    'X-Custom-Header': 'value'
  }
});
// 요청 URL: /users?page=1&limit=20 (헤더 포함)
```

### 헤더 추가

```typescript
// 객체 형식
const options1 = {
  headers: {
    'Authorization': 'Bearer token',
    'X-Custom-Header': 'value'
  }
};

// Headers 객체
const headers = new Headers();
headers.append('Authorization', 'Bearer token');
const options2 = {
  headers: headers
};

// 배열 형식
const options3 = {
  headers: [
    ['Authorization', 'Bearer token'],
    ['X-Custom-Header', 'value']
  ]
};

const data = await api.get<any>('/data', options1);
```

## 기타

- `Content-Type: application/json`이 기본값
- `params` 옵션을 사용하여 쿼리 파라미터를 자동으로 URL 인코딩
- 모든 HTTP 메서드(GET, POST, PUT, PATCH, DELETE)에서 params 사용 가능
- interceptor, token은 추후 인증 관련 로직 작업 시 별도 파일로 추가 예정
