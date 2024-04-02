# Table of Contents

- [Create Comment](#create-comment)
  - [Request](#request)
  - [Response](#response)
    - [Success](#success)
    - [Fail](#fail)
- [List Comments](#list-comments)
  - [Request](#request-1)
  - [Response](#response-1)
    - [Success](#success-1)
    - [Fail](#fail-1)
- [Replace Comment](#replace-comment)
  - [Request](#request-2)
  - [Response](#response-2)
    - [Success](#success-2)
    - [Fail](#fail-2)
- [Delete Comment](#delete-comment)
  - [Request](#request-3)
  - [Response](#response-3)
    - [Success](#success-3)
    - [Fail](#fail-3)


# Create Comment
## Request

- URL

| HTTP Method | URL                |
| ----------- | ------------------ |
| POST        | `/api/v1/comments` | 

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

```json
{
    "movieName": "Mad Max",
    "content": "{comment_content}"
}
```


## Response

### Success
- Status code 
	- 200
- Body (empty)
```json
{
	"comment": {
      "id": 213,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "movieName": "Mad Max",
      "content": "{comment_content}",
      "createdAt": "2023-04-02T15:08:00+09:00",
      "updatedAt": "2023-04-02T15:08:00+09:00"
    }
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

# List Comments
## Request

- URL

| HTTP Method | URL                |
| ----------- | ------------------ |
| GET         | `/api/v1/comments` | 

- Query Parameters

| Key        | Type   | Value Description                                                                                                |
| ---------- | ------ | ---------------------------------------------------------------------------------------------------------------- |
| nickname   | string | Keyword to search by user's nickname.                                                                            |
| movieName  | string | Keyword to search by movie name.                                                                                 |
| sortBy     | string | Sort criteria. Valid keys are `createdAt`, `movieName`. (Default: `createdAt`)                                  |
| direction  | string | Criteria for Listing Order. Can be `asc` or `desc`. (Default: `desc`)                                            |
| pageOffset | int32  | Requested page number. (Default: `1`)                                                                            |
| pageSize   | int32  | The maximum number of reviews to return per page. Acceptable values are `1` to `100`, inclusive. (Default: `10`) |

**If both movieName and userName values ​​are set, the result that satisfies both conditions is returned.**

- Headers

| Key | Value Description |
| --- | ----------------- |


## Response

### Success
- Status code 
	- 200
- Body

```jsonc
{
  "comments": [
    {
      "id": 123,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "movieName": "Mad Max",
      "content": "{comment_content}",
      "createdAt": "2023-04-02T15:08:00+09:00",
      "updatedAt": "2023-04-02T15:08:00+09:00"
    },
  ],
  "pagination": {
    "pageOffset": 1,
    "pageSize": 10,
    "totalEntryCount": 123
    "totalPageCount": 13,
    "direction": "desc",
    "sortBy": "createdAt"
  },
  "filter": {
    "nickname": "foo", // If the value is not set, the key will also disappear
    "movieName": "bar" // If the value is not set, the key will also disappear
  }
}
```

**The presence of fields in the resulting JSON is determined by whether the filter value is set.**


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


# Replace Comment
## Request

- URL

| HTTP Method | URL                            |
| ----------- | ------------------------------ |
| PUT         | `/api/v1/comments/{commentId}` | 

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
```json
{
    "movieName": "Mad Max",
    "content": "{comment_content}",
}
```


## Response

### Success
- Status code 
	- 200
- Body

```json
{
    "comment": {
      "id": 213,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "movieName": "Mad Max",
      "content": "{comment_content}",
      "createdAt": "2023-04-02T15:08:00+09:00",
      "updatedAt": "2023-04-02T15:08:00+09:00"
    }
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

# Delete Comment
## Request

- URL

| HTTP Method | URL                            |
| ----------- | ------------------------------ |
| DELETE      | `/api/v1/comments/{commentId}` | 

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
    "messages": ["{error_message}"]
}
```