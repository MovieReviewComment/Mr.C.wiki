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
    "id": 213,
    "uid": "uid1",
    "userName": "James",
    "movieName": "Mad Max",
    "content": "{review_content}",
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
    "msg": "Error message"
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
    "id": 123,
    "uid": "uid1",
    "userName": "James",
    "movieName": "Mad Max",
    "content": "{review_content}",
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
    "msg": "Error message"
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
| userName   | string | Keyword to search by user's name.                                                                                |
| movieName  | string | Keyword to search by movie name.                                                                                 |
| sortBy     | string  | Sort criteria. Valid keys are `createdAt`, `movieName`. (Default: `createdAt`)                                   |
| direction  | string | Criteria for Listing Order. Can be `asc` or `desc`. (Default: `desc`)                                            |
| pageOffset | int32  | Requested page number. (Default: `0`)                                                                            |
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

```json
{
  "reviews": [
    {
      "id": 123,
      "uid": "uid1",
      "userName": "James",
      "movieName": "Mad Max",
      "content": "{review_content}",
      "createdAt": "2023-04-02T15:08:00+09:00",
      "updatedAt": "2023-04-02T15:08:00+09:00"
    },
  ],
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
    "movieName": "Mad Max",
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
    "id": 123,
    "uid": "uid1",
    "userName": "James",
    "movieName": "Mad Max",
    "content": "{review_content}",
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
    "msg": "Error message"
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
| pageOffset | int32  | Requested page number. (Default: `0`)                                                                            |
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
      "uid": "uid1",
      "userName": "James",
      "content": "{reply_content}",
      "createdAt": "2023-04-02T15:08:00+09:00",
      "updatedAt": "2023-04-02T15:08:00+09:00"
    },
  ],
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
    "id": 123,
    "reviewId": 456,
    "uid": "uid1",
    "userName": "James",
    "content": "{reply_content}",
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
    "msg": "Error message"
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