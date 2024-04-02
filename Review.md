# Table of Contents

- [Create Review](#create-review)
  - [Request](#request)
  - [Response](#response)
    - [Success](#success)
    - [Fail](#fail)
- [Get Review Detail](#get-review-detail)
  - [Request](#request-1)
  - [Response](#response-1)
    - [Success](#success-1)
    - [Fail](#fail-1)
- [List Reviews](#list-reviews)
  - [Request](#request-2)
  - [Response](#response-2)
    - [Success](#success-2)
    - [Fail](#fail-2)
- [Replace Review](#replace-review)
  - [Request](#request-3)
  - [Response](#response-3)
    - [Success](#success-3)
    - [Fail](#fail-3)
- [Delete Review](#delete-review)
  - [Request](#request-4)
  - [Response](#response-4)
    - [Success](#success-4)
    - [Fail](#fail-4)
- [Create Review Reply](#create-review-reply)
  - [Request](#request-5)
  - [Response](#response-5)
    - [Success](#success-5)
    - [Fail](#fail-5)
- [List Review Replies](#list-review-replies)
  - [Request](#request-6)
  - [Response](#response-6)
    - [Success](#success-6)
    - [Fail](#fail-6)
- [Replace Review Reply](#replace-review-reply)
  - [Request](#request-7)
  - [Response](#response-7)
    - [Success](#success-7)
    - [Fail](#fail-7)
- [Delete Review Reply](#delete-review-reply)
  - [Request](#request-8)
  - [Response](#response-8)
    - [Success](#success-8)
    - [Fail](#fail-8)

# Create Review
## Request

- URL

| HTTP Method | URL               |
| ----------- | ----------------- |
| POST        | `/api/v1/reviews` | 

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
    "title": "매드맥스 리뷰~",
    "movieName": "Mad Max",
    "content": "{review_content}",
}
```


## Response

### Success
- Status code 
	- 200
- Body (empty)
```json
{
    "review": {
      "id": 213,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "title": "매드맥스 리뷰~",
      "movieName": "Mad Max",
      "content": "{review_content}",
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



# Get Review Detail
## Request

- URL

| HTTP Method | URL                          |
| ----------- | ---------------------------- |
| GET         | `/api/v1/reviews/{reviewId}` |

- Query Parameters

| Key | Type | Value Description | 
| --- | ---- | ----------------- |

- Headers

| Key | Value Description |
| --- | ----------------- |


## Response

### Success
- Status code 
	- 200
- Body

```json
{
    "review": {
      "id": 213,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "title": "매드맥스 리뷰~",
      "movieName": "Mad Max",
      "content": "{review_content}",
      "replyCount": 12,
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


# List Reviews
## Request

- URL

| HTTP Method | URL               |
| ----------- | ----------------- |
| GET         | `/api/v1/reviews` |

- Query Parameters

| Key        | Type   | Value Description                                                                                                |
| ---------- | ------ | ---------------------------------------------------------------------------------------------------------------- |
| nickname   | string | Keyword to search by user's nickname.                                                                            |
| title      | string | Keyword to search by review's title                                                                              | 
| movieName  | string | Keyword to search by movie name.                                                                                 |
| sortBy     | string | Sort criteria. Valid keys are `createdAt`, `movieName`. (Default: `createdAt`)                                   |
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
  "reviews": [
    {
      "id": 123,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "title": "매드맥스 리뷰~",
      "movieName": "Mad Max",
      "content": "{review_content}",
      "replyCount": 12,
      "createdAt": "2023-04-02T15:08:00+09:00",
      "updatedAt": "2023-04-02T15:08:00+09:00"
    },
  ],
  "pagination": {
    "pageOffset": 1,
    "pageSize": 10,
    "totalEntryCount": 123,
    "totalPageCount": 13,
    "direction": "desc",
    "sortBy": "createdAt"
  },
  "filter": {
    "nickame": "foo", // If the value is not set, the key will also disappear
    "title": "매드 맥스", // If the value is not set, the key will also disappear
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


# Replace Review
## Request

- URL

| HTTP Method | URL                          |
| ----------- | ---------------------------- |
| PUT         | `/api/v1/reviews/{reviewId}` |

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
    "title": "매드맥스 리뷰~",
    "content": "{review_content}",
}
```


## Response

### Success
- Status code 
	- 200
- Body

```json
{
    "review": {
      "id": 123,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "title": "매드맥스 리뷰~",
      "movieName": "Mad Max",
      "content": "{review_content}",
      "replyCount": 12,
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

# Delete Review
## Request

- URL

| HTTP Method | URL                          |
| ----------- | ---------------------------- |
| DELETE      | `/api/v1/reviews/{reviewId}` |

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

# Create Review Reply
## Request

- URL

| HTTP Method | URL                                  |
| ----------- | ------------------------------------ |
| POST        | `/api/v1/reviews/{reviewId}/replies` | 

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
    "content": "{reply_content}",
}
```


## Response

### Success
- Status code 
	- 200
- Body (empty)
```json
{
    "reply": {
      "id": 213,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "content": "{reply_content}",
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


# List Review Replies
## Request

- URL

| HTTP Method | URL                                  |
| ----------- | ------------------------------------ |
| POST        | `/api/v1/reviews/{reviewId}/replies` | 

- Query Parameters

| Key        | Type   | Value Description                                                                                                |
| ---------- | ------ | ---------------------------------------------------------------------------------------------------------------- |
| direction  | string | Criteria for Listing Order. The sort order is `createdAt`. Can be `asc` or `desc`. (Default: `desc`)             |
| pageOffset | int32  | Requested page number. (Default: `1`)                                                                            |
| pageSize   | int32  | The maximum number of reviews to return per page. Acceptable values are `1` to `100`, inclusive. (Default: `10`) | 

- Headers

| Key | Value Description |
| --- | ----------------- |


## Response

### Success
- Status code 
	- 200
- Body

```json
{
  "replies": [
    {
      "id": 123,
      "reviewId": 456,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "content": "{reply_content}",
      "createdAt": "2023-04-02T15:08:00+09:00",
      "updatedAt": "2023-04-02T15:08:00+09:00"
    },
  ],
  "pagination": {
    "pageOffset": 1,
    "pageSize": 10,
    "totalEntryCount": 123,
    "totalPageCount": 13,
    "direction": "desc",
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

# Replace Review Reply
## Request

- URL

| HTTP Method | URL                                            |
| ----------- | ---------------------------------------------- |
| PUT         | `/api/v1/reviews/{reviewId}/replies/{replyId}` | 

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
    "content": "{reply_content}",
}
```


## Response

### Success
- Status code 
	- 200
- Body

```json
{
    "reply": {
      "id": 213,
      "userId": "{UUID v4}",
      "nickname": "신비로운 평론가 붉은 여우",
      "tag": "#MQ3B",
      "content": "{reply_content}",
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

# Delete Review Reply
## Request

- URL

| HTTP Method | URL                                            |
| ----------- | ---------------------------------------------- |
| DELETE      | `/api/v1/reviews/{reviewId}/replies/{replyId}` | 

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