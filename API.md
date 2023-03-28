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


## Assessment
| REST Method | HTTP Method | URL                                   | Description             |
| ----------- | ----------- | ------------------------------------- |:----------------------- |
| Create      | POST        | `/api/v1/assessments`                 | Create a assessment     |
| Get         | GET         | `/api/v1/assessments/{assessment_id}` | Get a assessment detail |
| List        | GET         | `/api/v1/assessments`                 | List assessments        |
| Replace     | PUT         | `/api/v1/assessments/{assessment_id}` | Replace a assessment    |
| Delete      | DELETE      | `/api/v1/assessments/{assessment_id}` | Delete a assessment     |
