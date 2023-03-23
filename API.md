## User
| Standard Method | HTTP Method   | URL                   | Description    |
| --------------- | ------------- | --------------------- | -------------- |
| Create          | POST          | `/v1/user/sign-up`    | Create account |
| Create          | POST          | `/v1/user/sign-in`    | Login account  |
| Delete          | DELETE        | `/v1/user/sign-out`   | Logout account |
| Delete          | DELETE        | `/v1/user/withdrawal` | Delete account |

## Movie
| Standard Method | HTTP Method   | URL                      | Description                 |
| --------------- | ------------- | ------------------------ | --------------------------- |
| Create          | POST          | `/v1/movies`             | Upload a movie              |
| Create          | POST          | `/v1/movies/*/covers/*`  | Upload movie cover pictures |
| Search          | GET           | `/v1/movies:search`      | Search movie                |
| Get             | GET           | `/v1/movies/*`           | Get a movie detail          |
| List            | GET           | `/v1/movies/*`           | List movie                  |
| List            | GET           | `/v1/movies/*/covers/*`  | Get movie cover pictures    |
| Update          | PATCH         | `/v1/movies/*`           | Update a movie              |
| Update          | PATCH         | `/v1/movies/*/covers/*`  | Update movie cover pictures |
| Delete          | DELETE        | `/v1/movies/*`           | Delete a movie              |

Method | API | Description
--------- | --------- | -----------
POST | /movie | Register a movie
POST | /movie/cover | Register movie cover pictures
GET | /movie/search | Search movie
GET | /movie/detail | Get movie detail
GET | /movie/list | Get movie list
GET | /movie/cover | Get movie cover picture
PATCH | /movie | Update a movie
PUT | /movie/cover | Update movie cover picture
DELETE | /movie/cover | Delete movie cover picture


## Review
Method | API | Description
--------- | --------- | -----------
POST | /review | Register a review
POST | /review/like | Register a review like
POST | /review/comment | Register a comment about review
GET | /review/detail | Get review detail
GET | /review/list | Get review list
GET | /review/likes | Get review like infos
GET | /review/comment/list | Get review comment list
PATCH | /review | Update a review
PATCH | /review/like | Update a review like
PUT | /review/comment | Update a review comment
DELETE | /review | Delete a review
DELETE | /review/comment | Delete a review comment

## Comment
Method | API | Description
--------- | --------- | -----------
POST | /comment | Register a comment
POST | /comment/like | Register a comment like
GET | /comment/detail | Get comment detail
GET | /comment/list | Get comment list
GET | /comment/likes | Get comment like infos
PATCH | /comment | Update a comment
PATCH | /comment/like | Update a comment like
DELETE | /comment | Delete a comment