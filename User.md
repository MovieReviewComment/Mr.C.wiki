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
    "idp": "google",
    "email": "user1@google.com",
    "accessLevel": 'USER' // USER: USER, DEVELOPER: DEVELOPER, ADMIN: ADMIN
}
```

### Fail
- Status code
	- 4xx
	- 5xx
- Body

```json
{
    "msg": "Error message"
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
    "accessLevel": 'USER' // USER: USER, DEVELOPER: DEVELOPER, ADMIN: ADMIN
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
    "idp": "google",
    "email": "user1@google.com",
    "accessLevel": 'USER' // USER: USER, DEVELOPER: DEVELOPER, ADMIN: ADMIN
}
```

### Fail
- Status code
	- 4xx
	- 5xx
- Body

```json
{
    "msg": "Error message"
}
```

# Delete User
## Request

- URL

| HTTP Method | URL                      |
| ----------- | ------------------------ |
| DELETE      | `/api/v1/users/{userId}` | 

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


- Body (empty)

## Response

### Success
- Status code 
	- 200
- Body (empty)

### Fail
- Status code
	- 4xx
	- 5xx
- Body

```json
{
    "msg": "Error message"
}
```