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
| List        | GET         | `/api/v1/admins`            | List admins        |
| Replace     | PUT         | `/api/v1/admins/{admin_id}` | Replace a admin    |
| Delete      | DELETE      | `/api/v1/admins/{admin_id}` | Delete a admin     |


## Review
| REST Method | HTTP Method | URL                                                 | Description              |
| ----------- | ----------- | --------------------------------------------------- | ------------------------ |
| Create      | POST        | `/api/v1/reviews`                                   | Create a review          |
| Create      | POST        | `/api/v1/reviews/{review_id}/comments`              | Create a review comment  |
| Get         | GET         | `/api/v1/reviews/{review_id}`                       | Get a review detail      |
| List        | GET         | `/api/v1/reviews`                                   | List reviews             |
| List        | GET         | `/api/v1/reviews/{review_id}/comments`              | List review comments     |
| Replace     | PUT         | `/api/v1/reviews/{review_id}`                       | Replace a review         |
| Replace     | PUT         | `/api/v1/reviews/{review_id}/comments/{comment_id}` | Replace a review comment |
| Delete      | DELETE      | `/api/v1/reviews/{review_id}`                       | Delete a review          |
| Delete      | DELETE      | `/api/v1/reviews/{review_id}/comments/{comment_id}` | Delete a review comment  |


## One Line Comment
| REST Method | HTTP Method | URL                                           | Description                   |
| ----------- | ----------- | --------------------------------------------- | ----------------------------- |
| Create      | POST        | `/api/v1/oneLineComments`                     | Create a one line comment     |
| Get         | GET         | `/api/v1/oneLineComments/{oneLineComment_id}` | Get a one line comment detail |
| List        | GET         | `/api/v1/oneLineComments`                     | List one line comments        |
| Replace     | PUT         | `/api/v1/oneLineComments/{oneLineComment_id}` | Replace one line comment      |
| Delete      | DELETE      | `/api/v1/oneLineComments/{oneLineComment_id}` | Delete a one line comment     |
