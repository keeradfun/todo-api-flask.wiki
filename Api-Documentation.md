## Authentication

The API requires authentication for certain endpoints. To authenticate, include the JWT token in the Authorization header of the API requests. You can generate an jwt token using User Login endpoint.

```
Authorization: Bearer <jwt_token>
```

## Users

**Base Url** - https://yourdomain.com/users

### Create

- **End Point** : '/create'
- **Method** : 'POST'
- **Description** : Create/Register a new user account.
- **Request Body** :

  ```
  {
    "username" : "tommy",
    "email" : "tommy@domain.com",
    "password" : "supersecretpassword"
  }
  ```

- **Success Response** -

  ```
  {
      "status": true,
      "user": {
          "id": 1
      }
  }

  ```
