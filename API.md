## User
| REST Method | HTTP Method | URL                       | Description    |
| ----------- | ----------- | ------------------------- | -------------- |
| Create      | POST        | `/api/v1/user/sign-in`    | Login account  |
| Delete      | DELETE      | `/api/v1/user/sign-out`   | Logout account |
| Delete      | DELETE      | `/api/v1/user/withdrawal` | Delete account |

## Admin
| REST Method | HTTP Method | URL                         | Description        |
| ----------- | ----------- | --------------------------- | ------------------ |
| Create      | POST        | `/api/v1/admins`            | Create a admin     |
| Get         | GET         | `/api/v1/admins/{admin_id}` | Get a admin detail |
| Replace     | PUT         | `/api/v1/admins/{admin_id}` | Replace a admin    |
| Delete      | DELETE      | `/api/v1/admins/{admin_id}` | Delete a admin     |


## Review
| REST Method | HTTP Method | URL                                              | Description            |
| ----------- | ----------- | ------------------------------------------------ | ---------------------- |
| Create      | POST        | `/api/v1/reviews`                                | Create a reply         |
| Create      | POST        | `/api/v1/reviews/{review_id}/replies`            | Create a review reply  |
| Get         | GET         | `/api/v1/reviews/{review_id}`                    | Get a review detail    |
| List        | GET         | `/api/v1/reviews`                                | List reviews           |
| List        | GET         | `/api/v1/reviews/{review_id}/replies`            | List review replies    |
| Replace     | PUT         | `/api/v1/reviews/{review_id}`                    | Replace a review       |
| Replace     | PUT         | `/api/v1/reviews/{review_id}/replies/{reply_id}` | Replace a review reply |
| Delete      | DELETE      | `/api/v1/reviews/{review_id}`                    | Delete a review        |
| Delete      | DELETE      | `/api/v1/reviews/{review_id}/replies/{reply_id}` | Delete a review reply  |


## Comment
| REST Method | HTTP Method | URL                             | Description          |
| ----------- | ----------- | ------------------------------- |:-------------------- |
| Create      | POST        | `/api/v1/comments`              | Create a comment     |
| Get         | GET         | `/api/v1/comments/{comment_id}` | Get a comment detail |
| List        | GET         | `/api/v1/comments`              | List comments        |
| Replace     | PUT         | `/api/v1/comments/{comment_id}` | Replace a comment    |
| Delete      | DELETE      | `/api/v1/comments/{comment_id}` | Delete a comment     |
