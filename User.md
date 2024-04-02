# Table of Contents

- [Get User Detail](#get-user-detail)
  - [Request](#request)
  - [Response](#response)
    - [Success](#success)
    - [Fail](#fail)
- [Replace User](#replace-user)
  - [Request](#request-1)
  - [Response](#response-1)
    - [Success](#success-1)
    - [Fail](#fail-1)


# Get User Detail
## Request

- URL

| HTTP Method | URL                      |
| ----------- | ------------------------ |
| GET         | `/api/v1/users/{userId}` | 

- Query Parameters

| Key | Type | Value Description | 
| --- | ---- | ----------------- |

- Headers

| Key           | Value Description      |
| ------------- | ---------------------- |
| Authorization | Token from Mr.C server |

- Cookies

| Key      | Value Description      |
| -------- | ---------------------- |
| mrcToken | Token from Mr.C server |

## Response

### Success
- Status code 
	- 200
- Body
```jsonc
{
    "id": "{UUID v4}",
    "nickname": "신비로운 평론가 붉은 여우",
    "tag": "#MQ3B",
    "idp": "GOOGLE",
    "email": "user1@google.com",
    "accessLevel": "USER", // USER: USER, DEVELOPER: DEVELOPER, ADMIN: ADMIN
    "createdAt": "2023-04-02T15:08:00+09:00",
    "updatedAt": "2023-04-02T15:08:00+09:00" 
}
```

### Fail
- Status code
	- 4xx
	- 5xx
- Body

```json
{
    "messages": ["{error_message}"]
}
```


# Replace User
## Request

- URL

| HTTP Method | URL                      |
| ----------- | ------------------------ |
| PUT         | `/api/v1/users/{userId}` | 

- Query Parameters

| Key | Type | Value Description | 
| --- | ---- | ----------------- |

- Headers

| Key           | Value Description      |
| ------------- | ---------------------- |
| Authorization | Token from Mr.C server |

- Cookies

| Key      | Value Description      |
| -------- | ---------------------- |
| mrcToken | Token from Mr.C server |

- Body
```jsonc
{
    "email": "user1@google.com",
    "accessLevel": "USER" // USER: USER, DEVELOPER: DEVELOPER, ADMIN: ADMIN
}
```

## Response

### Success
- Status code 
	- 200
- Body
```jsonc
{
    "id": "{UUID v4}",
    "nickname": "신비로운 평론가 붉은 여우",
    "tag": "#MQ3B",
    "idp": "GOOGLE",
    "email": "user1@google.com",
    "accessLevel": "USER", // USER: USER, DEVELOPER: DEVELOPER, ADMIN: ADMIN
    "createdAt": "2023-04-02T15:08:00+09:00",
    "updatedAt": "2023-04-02T15:08:00+09:00" 
}
```

### Fail
- Status code
	- 4xx
	- 5xx
- Body

```json
{
    "messages": ["{error_message}"]
}
```