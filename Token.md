# ID Token 

```json
{
    "uid": "uid1",
    "displayName": "James",
    "email": "user1@google.com",
    "photoURL": "http://www.example.com/12345678/photo.png",
}
```


# User Token

```json
{
    "uid": "uid1",
    "userName": "James", // Same as ID token's displayName
    "userEmail": "user1@google.com", // Same as ID token's email
    "userPhotoURL": "http://www.example.com/12345678/photo.png", // Same as ID token's photoURL
    "accessLevel": "user" // 'user', 'developer', 'admin'
}
```