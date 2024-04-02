# Table of Contents

- [Login](#login)
  - [Request](#request)
  - [Response](#response)
    - [Success](#success)
    - [Fail](#fail)
- [Get ID token](#get-id-token)
  - [Request](#request-1)
  - [Response](#response-1)
    - [Success](#success-1)
    - [Fail](#fail-1)
- [Logout](#logout)
  - [Request](#request-2)
  - [Response](#response-2)
    - [Success](#success-2)
    - [Fail](#fail-2)


# Login
## Request

- URL

| HTTP Method | URL                      |
| ----------- | ------------------------ |
| GET         | `/api/v1/google/sign-in` | 

- Query Parameters

| Key | Type | Value Description | 
| --- | ---- | ----------------- |

- Headers 

| Key | Value Description |
| --- | ----------------- |


## Response

### Success
- Status code 
	- 302

- Cookies (empty)

- Body (empty)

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

# Get ID token

## Request

- URL

| HTTP Method | URL                            |
| ----------- | ------------------------------ |
| GET         | `/api/v1/google/sign-in/token` | 

- Query Parameters

| Key   | Type    | Value Description                     |
| ----- | ------- | ------------------------------------- |
| code  | unknown | Authorization code from Google        |
| state | UUID v4 | Random string for prevent CSRF attack |

- Headers

| Key           | Value Description              |
| ------------- | ------------------------------ |

## Response

### Success
- Status code 
	- 302

- Cookies

| Key      | Value Description      |
| -------- | ---------------------- |
| mrcToken | Token from Mr.C server |

- Body (empty)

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


# Logout
## Request

- URL

| HTTP Method | URL                     |
| ----------- | ----------------------- |
| GET         | `/api/v1/auth/sign-out` |

- Query Parameters

| Key | type | Value Description | 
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
- Body (Empty)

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
