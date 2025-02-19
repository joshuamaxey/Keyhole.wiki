## USER ROUTES

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/session/current`
  * Body: none

* Successful Response when there is a logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "johndoe",
        "email": "john.doe@example.com",
        "name": "John Doe"
      }
    }
    ```

* Successful Response when there is no logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/session/login`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.doe@example.com",
      "password": "securepassword"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "johndoe",
        "email": "john.doe@example.com",
        "name": "John Doe"
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/session/signup`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "johndoe",
      "email": "john.doe@example.com",
      "password": "securepassword",
      "name": "John Doe"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "johndoe",
        "email": "john.doe@example.com",
        "name": "John Doe"
      }
    }
    ```

* Error Response: User already exists with the specified email or username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "password": "Password greater than four characters is required"
      }
    }
    ```

## POST ROUTES

### Get All Posts

Retrieves a list of all posts.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: `/api/posts`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "posts": [
        {
          "id": 1,
          "user_id": 5,
          "community_id": 2,
          "content": "This is a sample post",
          "created_at": "2025-02-18T12:34:56Z",
          "updated_at": "2025-02-18T12:34:56Z"
        }
      ]
    }
    ```

### Create a Post

Creates a new post.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: `/api/posts`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "community_id": 2,
      "content": "This is my new post"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 10,
      "user_id": 5,
      "community_id": 2,
      "content": "This is my new post",
      "created_at": "2025-02-18T12:34:56Z",
      "updated_at": "2025-02-18T12:34:56Z"
    }
    ```

### Update a Post

Updates an existing post.

* Require Authentication: true
* Request
  * Method: PUT
  * Route path: `/api/posts/:post_id`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "content": "This is my updated post"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 10,
      "user_id": 5,
      "community_id": 2,
      "content": "This is my updated post",
      "created_at": "2025-02-18T12:34:56Z",
      "updated_at": "2025-02-18T13:00:00Z"
    }
    ```

### Delete a Post

Deletes a post.

* Require Authentication: true
* Request
  * Method: DELETE
  * Route path: `/api/posts/:post_id`
  * Body: none

* Successful Response
  * Status Code: 204
  * Headers:
    * Content-Type: application/json
  * Body: none

## COMMENT ROUTES

### Get Comments for a Post

Retrieves all comments associated with a specific post.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: `/api/posts/:postId/comments`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "comments": [
        {
          "id": 1,
          "postId": 10,
          "userId": 2,
          "content": "This is a comment.",
          "createdAt": "2025-02-18T12:00:00Z",
          "updatedAt": "2025-02-18T12:00:00Z"
        }
      ]
    }
    ```

### Create a Comment

Allows an authenticated user to create a comment on a specific post.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: `/api/posts/:postId/comments`
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "content": "This is my comment."
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "id": 2,
      "postId": 10,
      "userId": 3,
      "content": "This is my comment.",
      "createdAt": "2025-02-18T12:30:00Z",
      "updatedAt": "2025-02-18T12:30:00Z"
    }
    ```

### Update a Comment

Allows an authenticated user to update one of their comments.

* Require Authentication: true
* Request
  * Method: PUT
  * Route path: `/api/comments/:commentId`
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "content": "Updated comment content."
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "id": 2,
      "postId": 10,
      "userId": 3,
      "content": "Updated comment content.",
      "createdAt": "2025-02-18T12:30:00Z",
      "updatedAt": "2025-02-18T12:45:00Z"
    }
    ```

### Delete a Comment

Allows an authenticated user to delete one of their comments.

* Require Authentication: true
* Request
  * Method: DELETE
  * Route path: `/api/comments/:commentId`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Comment successfully deleted."
    }
    ```
