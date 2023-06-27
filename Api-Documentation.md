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

### Login

- **End Point** : '/login'
- **Method** : 'POST'
- **Description** : Authenticate and retrieve the JWT token for a user.
- **Request Body** :

  ```
  {
    "email" : "tommy@domain.com",
    "password" : "supersecretpassword"
  }
  ```

- **Success Response** -

  ```
  {
    "status": true,
    "user": {
        "email": "tommy@domain.com",
        "id": 1,
        "username": "keera",
        "superadmin": false,
        "active": true
    },
    "token": "supersecretjwttoken"
  }

  ```

### Get users list

- **End Point** : '/users'
- **Authentication** : Required and the user should be super admin
- **Method** : 'GET'
- **Description** : Get list of users.
- **Success Response** -

  ```
  {
    "status": true,
    "users": [
        {
            "email": "user1@example.com",
            "id": 1,
            "username": "user1",
            "superadmin": false,
            "active": false
        },
        {
            "email": "user2@example.com",
            "id": 2,
            "username": "user2",
            "superadmin": false,
            "active": false
        }
    ]
  }

  ```

### Update password

- **End Point** : '/'
- **Method** : 'PUT'
- **Description** : Update new password.
- **Request Body** :

  ```
  {
    "password" : "SuperSecretPassword",
    "password2" : "SuperSecretPassword"
  }
  ```

- **Success Response** -

  ```
  {
    "status": true,
    "message": "success"
  }

  ```

## User

**Base Url** - https://yourdomain.com/user

### Get user data by id

- **End Point** : '/:id'
- **Authentication** : Required and the user should be super admin or user id should be equal to the param id
- **Method** : 'GET'
- **Description** : Get user data
- **Param** :
  ```
      id :  Integer user id
  ```
- **Success Response** -

  ```
  {
    "status": true,
    "user": {
        "email": "user1@example.com",
        "id": 1,
        "username": "user1",
        "superadmin": false,
        "active": false
    }
  }

  ```

### Update user

- **End Point** : '/:id'
- **Authentication** : Required and the user should be super admin
- **Method** : 'PUT'
- **Description** : Get user data
- **Param** :

  ```
    id :  Integer user id
  ```

  - **Request Body** :

    ```
        {
            "email" : "example@email.com",
            "active" : true,
            "username" : "dommy",
            "superadmin" : false
        }
    ```

- **Success Response** -

  ```
  {
    "status": true,
    "user": {
        "email": "example@email.com",
        "id": 2,
        "username": "dommy",
        "superadmin": false,
        "active": true
    }
  }

  ```

### Delete user

- **End Point** : '/:id'
- **Authentication** : Required and the user should be super admin and can not delete the same user
- **Method** : 'DELETE'
- **Description** : Delete a user
- **Param** :
  ```
      id :  Integer user id
  ```
- **Success Response** -

  ```
  {
    "status": true,
    "message": "success"
  }

  ```

## Tasks

**Base Url** - https://yourdomain.com/tasks

### Create

- **End Point** : '/'
- **Method** : 'POST'
- **Authentication** : Required
- **Description** : Create a new task for authenticated user
- **Request Body** :

  ```
  {
    "title" : "my first taks",
    "description" : "This task shall be done",
    "deadline" : "2023-06-26T08:49:01+0000"
  }
  ```

- **Success Response** -

  ```
  {
    "status": true,
    "task": {
        "title": "my first taks",
        "id": 1,
        "status": "PENDING",
        "updated_at": null,
        "description": "This task shall be done",
        "created_at": "2023-06-27T13:22:04.409082+05:30",
        "deadline": "2023-06-26T14:19:01"
    }
  }

  ```

### Get tasks list

- **End Point** : '/'
- **Authentication** : Required
- **Method** : 'GET'
- **Description** : Get list of all the tasks created by the authenticated user.
- **Success Response** -

  ```
  {
    "status": true,
    "tasks": [
        {
            "title": "my first taks",
            "id": 1,
            "status": "PENDING",
            "updated_at": null,
            "description": "This task shall be done",
            "created_at": "2023-06-27T13:22:04.409082+05:30",
            "deadline": "2023-06-26T14:19:01"
        },
        {
            "title": "my first taks",
            "id": 2,
            "status": "PENDING",
            "updated_at": null,
            "description": "This task shall be done",
            "created_at": "2023-06-27T13:24:06.507318+05:30",
            "deadline": "2023-06-26T14:19:01"
        }
    ]
  }
  ```

### Filter

- **End Point** : '/filter'
- **Method** : 'POST'
- **Authentication** : Required
- **Description** : To filter tasks based on specific fields, use the following filters:

  ```
  Title: Filters tasks that contain the specified string in the title.
  Description: Filters tasks that contain the specified string in the description.
  Status: Filters tasks based on their status. The allowed options are 'PENDING', 'ONGOING', and 'COMPLETED'.
  Deadline: Filters tasks that have a deadline matching the specified datetime.
  ```

- **Request Body** :

  ```
  {
    "title" : "my",
    "description" : "This",
    "deadline" : "2023-06-26T08:49:01+0000",
    "status" : "PENDING"
  }
  ```

- **Success Response** -

  ```
  {
    "status": true,
    "tasks": [
        {
            "title": "my first taks",
            "id": 1,
            "status": "PENDING",
            "updated_at": null,
            "description": "This task shall be done",
            "created_at": "2023-06-27T13:22:04.409082+05:30",
            "deadline": "2023-06-26T14:19:01"
        },
        {
            "title": "my first taks",
            "id": 2,
            "status": "PENDING",
            "updated_at": null,
            "description": "This task shall be done",
            "created_at": "2023-06-27T13:24:06.507318+05:30",
            "deadline": "2023-06-26T14:19:01"
        }
    ]
  }

  ```

## Task

**Base Url** - https://yourdomain.com/task

### Get task by id

- **End Point** : '/:id'
- **Authentication** : Required and taskid should be created by the user
- **Method** : 'GET'
- **Description** : Get task data
- **Param** :
  ```
      id :  Integer task id
  ```
- **Success Response** -

  ```
  {
    "status": true,
    "user": {
        "title": "my first taks",
        "id": 1,
        "status": "PENDING",
        "updated_at": null,
        "description": "This task shall be done",
        "created_at": "2023-06-27T13:22:04.409082+05:30",
        "deadline": "2023-06-26T14:19:01"
    }
  }

  ```

### Update task

- **End Point** : '/:id'
- **Authentication** : Required and the task should be created by the user
- **Method** : 'PUT'
- **Description** : Update task created the the user
- **Param** :

  ```
    id :  Integer user id
  ```

  - **Request Body** :

    ```
    {
            "title" : "THis is changed task",
            "description" : "changed it so that you can see",
            "status" : "COMPLETED",
            "deadline" : "2023-06-23T14:19:01"

    }
    ```

- **Success Response** -

  ```
  {
    "status": true,
    "user": {
        "title": "THis is changed task",
        "id": 1,
        "status": "COMPLETED",
        "updated_at": "2023-06-27T13:33:48.075816+05:30",
        "description": "changed it so that you can see",
        "created_at": "2023-06-27T13:22:04.409082+05:30",
        "deadline": "2023-06-23T14:19:01"
    }
  }

  ```

### Delete task

- **End Point** : '/:id'
- **Authentication** : Required and the task should be created by the user
- **Method** : 'DELETE'
- **Description** : Delete a task
- **Param** :
  ```
      id :  Integer task id
  ```
- **Success Response** -

  ```
  {
    "status": true,
    "message": "success"
  }

  ```




