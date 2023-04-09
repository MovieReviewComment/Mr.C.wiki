#  Login
## Request

- URL

| HTTP Method | URL                    |
| ----------- | ---------------------- |
| POST        | `/api/v1/auth/sign-in` |

- Query Parameters

| Key | Type | Value Description | 
| --- | ---- | ----------------- |

- Headers

| Key            | Value Description      |
| -------------- | ---------------------- |
| X-MRC-ID-TOKEN | ID token from Firebase |

- Body (empty)

## Response

### Success
- Status code 
	- 200

- Cookies

| Key            | Value Description      |
| -------------- | ---------------------- |
| MRC_User_Token | Token from Mr.C server |

- Body (empty)

### Fail
- Status code
	- 4xx
	- 5xx

- Body

```json
{
    "msg": "error message"
}
```


# Logout
## Request

- URL

| HTTP Method | URL                    |
| ----------- | ---------------------- |
| POST        | `/api/v1/auth/sign-out` |

- Query Parameters

| Key | type | Value Description | 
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
- Body (Empty)

### Fail
- Status code
	- 4xx
	- 5xx
- Body

```json
{
    "msg": "error message"
}
```
