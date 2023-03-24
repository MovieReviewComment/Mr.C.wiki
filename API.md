## User
| Standard Method | HTTP Method   | URL                       | Description    |
| --------------- | ------------- | ------------------------- | -------------- |
| Create          | POST          | `/api/v1/user/sign-up`    | Create account |
| Create          | POST          | `/api/v1/user/sign-in`    | Login account  |
| Delete          | DELETE        | `/api/v1/user/sign-out`   | Logout account |
| Delete          | DELETE        | `/api/v1/user/withdrawal` | Delete account |

## Movie
| Standard Method | HTTP Method   | URL                          | Description                 |
| --------------- | ------------- | ---------------------------- | ---------------------------- |
| Create          | POST          | `/api/v1/movies`             | Create a movie              |
| Create          | POST          | `/api/v1/movies/{movie_id}/covers` | Create movie cover pictures |
| Create          | POST          | `/api/v1/movies/{movie_id}/reviews` | Create a movie review |
| Create          | POST          | `/api/v1/movies/{movie_id}/reviews/{review_id}/likes` | Create a movie  review like |
| Get             | GET           | `/api/v1/movies/{movie_id}`        | Get a movie detail          |
| List            | GET           | `/api/v1/movies`             | List movie                  |
| List            | GET           | `/api/v1/movies/{movie_id}/covers`    | List movie cover pictures   |
| Replace         | PUT           | `/api/v1/movies/{movie_id}`           | Replace a movie             |
| Replace         | PUT           | `/api/v1/movies/{movie_id}/covers/`  | Replace movie cover pictures|
| Delete          | DELETE        | `/api/v1/movies/{movie_id}`           | Delete a movie              |
