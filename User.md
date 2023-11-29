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

| Key              | Value Description      |
| ---------------- | ---------------------- |
| X-MRC-USER-TOKEN | Token from Mr.C server |

- Cookies

| Key            | Value Description      |
| -------------- | ---------------------- |
| MRC_User_Token | Token from Mr.C server |

## Response

### Success
- Status code 
	- 200
- Body
```json
{
    "userId": "{UUID v4}",
    "nickname": "신비로운 평론가 붉은 여우",
    "userEmail": "user1@google.com",
    "accessLevel": 1 // USER: 1, DEVELOPER: 2, ADMIN: 3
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

| Key              | Value Description      |
| ---------------- | ---------------------- |
| X-MRC-USER-TOKEN | Token from Mr.C server |

- Cookies

| Key            | Value Description      |
| -------------- | ---------------------- |
| MRC_User_Token | Token from Mr.C server |

- Body
```json
{
    "userEmail": "user1@google.com",
    "accessLevel": 1 // USER: 1, DEVELOPER: 2, ADMIN: 3
}
```

## Response

### Success
- Status code 
	- 200
- Body
```json
{
    "userId": "{UUID v4}",
    "nickname": "신비로운 평론가 붉은 여우",
    "userEmail": "user1@google.com",
    "userPhotoURL": "http://www.example.com/12345678/photo.png",
    "accessLevel": 1 // USER: 1, DEVELOPER: 2, ADMIN: 3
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

| Key              | Value Description      |
| ---------------- | ---------------------- |
| X-MRC-USER-TOKEN | Token from Mr.C server |

- Cookies

| Key            | Value Description      |
| -------------- | ---------------------- |
| MRC_User_Token | Token from Mr.C server |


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