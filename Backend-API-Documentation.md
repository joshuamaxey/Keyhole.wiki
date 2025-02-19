## Introduction

The Backend API Documentation provides a guide to the endpoints and functionalities of the Keyhole application. It is organized by feature and outlines the available routes, request methods, expected request bodies, and the structure of both successful and error responses. Understanding the API helps us to effectively interact with the backend services of the application.

## USER ROUTES

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: ✅ Yes 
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

* Require Authentication: ❌ No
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

* Require Authentication: ❌ No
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

* Require Authentication: ❌ No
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

* Require Authentication: ✅ Yes 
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

* Require Authentication: ✅ Yes 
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

* Require Authentication: ✅ Yes 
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

* Require Authentication: ❌ No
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

* Require Authentication: ✅ Yes 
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

* Require Authentication: ✅ Yes 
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

* Require Authentication: ✅ Yes 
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

## **COMMUNITY ROUTES**  

### **Get All Communities**  
Retrieves a list of all communities.  

- **Require Authentication**: ❌ No  
- **Request**  
  - **Method**: `GET`  
  - **Route Path**: `/api/communities`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "communities": [
        {
          "id": 1,
          "name": "Tech Enthusiasts",
          "description": "A community for tech lovers",
          "creator_id": 5,
          "created_at": "2024-01-15T12:00:00Z"
        },
        {
          "id": 2,
          "name": "Book Club",
          "description": "A place for bookworms to unite",
          "creator_id": 3,
          "created_at": "2024-02-10T15:30:00Z"
        }
      ]
    }
    ```  

---

### **Get a Single Community by ID**  
Retrieves details about a specific community.  

- **Require Authentication**: ❌ No  
- **Request**  
  - **Method**: `GET`  
  - **Route Path**: `/api/communities/:community_id`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "id": 1,
      "name": "Tech Enthusiasts",
      "description": "A community for tech lovers",
      "creator_id": 5,
      "created_at": "2024-01-15T12:00:00Z"
    }
    ```  

- **Error Response: Community Not Found**  
  - **Status Code**: `404 Not Found`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Community not found"
    }
    ```  

---

### **Create a Community**  
Allows an authenticated user to create a new community.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `POST`  
  - **Route Path**: `/api/communities`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "name": "Gaming Hub",
      "description": "A community for gamers"
    }
    ```  

- **Successful Response**  
  - **Status Code**: `201 Created`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "id": 3,
      "name": "Gaming Hub",
      "description": "A community for gamers",
      "creator_id": 7,
      "created_at": "2024-03-05T18:45:00Z"
    }
    ```  

- **Error Response: Missing Required Fields**  
  - **Status Code**: `400 Bad Request`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Bad Request",
      "errors": {
        "name": "Community name is required"
      }
    }
    ```  

---

### **Update a Community**  
Allows the creator of a community to update its details.  

- **Require Authentication**: ✅ Yes (Must be the community creator)  
- **Request**  
  - **Method**: `PUT`  
  - **Route Path**: `/api/communities/:community_id`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "name": "Updated Community Name",
      "description": "An updated description for this community"
    }
    ```  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "id": 1,
      "name": "Updated Community Name",
      "description": "An updated description for this community",
      "creator_id": 5,
      "created_at": "2024-01-15T12:00:00Z"
    }
    ```  

- **Error Response: Not Authorized**  
  - **Status Code**: `403 Forbidden`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "You are not authorized to update this community"
    }
    ```  

---

### **Delete a Community**  
Allows the creator of a community to delete it.  

- **Require Authentication**: ✅ Yes (Must be the community creator)  
- **Request**  
  - **Method**: `DELETE`  
  - **Route Path**: `/api/communities/:community_id`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `204 No Content`  

- **Error Response: Not Authorized**  
  - **Status Code**: `403 Forbidden`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "You are not authorized to delete this community"
    }
    ```  

---

### **Join a Community**  
Allows an authenticated user to join a community.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `POST`  
  - **Route Path**: `/api/communities/:community_id/join`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Successfully joined the community"
    }
    ```  

- **Error Response: Already a Member**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You are already a member of this community"
    }
    ```  

---

### **Leave a Community**  
Allows an authenticated user to leave a community.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `DELETE`  
  - **Route Path**: `/api/communities/:community_id/leave`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Body**:  
    ```json
    {
      "message": "Successfully left the community"
    }
    ```  

- **Error Response: Not a Member**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You are not a member of this community"
    }
    ```  

## **LIKE ROUTES**  

### **Like a Post**  
Allows an authenticated user to like a post.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `POST`  
  - **Route Path**: `/api/posts/:post_id/like`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Post liked successfully",
      "likes_count": 12
    }
    ```  

- **Error Response: Already Liked**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You have already liked this post"
    }
    ```  

---

### **Unlike a Post**  
Allows an authenticated user to remove their like from a post.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `DELETE`  
  - **Route Path**: `/api/posts/:post_id/like`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Post unliked successfully",
      "likes_count": 11
    }
    ```  

- **Error Response: Not Liked Yet**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You have not liked this post"
    }
    ```  

---

### **Like a Comment**  
Allows an authenticated user to like a comment.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `POST`  
  - **Route Path**: `/api/comments/:comment_id/like`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Comment liked successfully",
      "likes_count": 5
    }
    ```  

- **Error Response: Already Liked**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You have already liked this comment"
    }
    ```  

---

### **Unlike a Comment**  
Allows an authenticated user to remove their like from a comment.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `DELETE`  
  - **Route Path**: `/api/comments/:comment_id/like`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Comment unliked successfully",
      "likes_count": 4
    }
    ```  

- **Error Response: Not Liked Yet**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You have not liked this comment"
    }
    ```  

Of course! Here are the **Tags** routes in isolation:  

---

## **TAG ROUTES**  

### **Add Tags to a Post**  
Allows an authenticated user to add tags to their own post.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `POST`  
  - **Route Path**: `/api/posts/:post_id/tags`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "tags": ["Flask", "React", "Web Development"]
    }
    ```  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Tags added successfully",
      "tags": ["Flask", "React", "Web Development"]
    }
    ```  

- **Error Response: Invalid Tags**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "Invalid tag format",
      "errors": {
        "tags": "Each tag must be a string and cannot exceed 50 characters"
      }
    }
    ```  

- **Error Response: Unauthorized**  
  - **Status Code**: `403 Forbidden`  
  - **Body**:  
    ```json
    {
      "message": "You are not authorized to add tags to this post"
    }
    ```  

### **Get Posts by Tag**  
Retrieves all posts associated with a specific tag.  

- **Require Authentication**: ❌ No  
- **Request**  
  - **Method**: `GET`  
  - **Route Path**: `/api/tags/:tag_name/posts`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "tag": "Flask",
      "posts": [
        {
          "id": 1,
          "title": "Building a REST API with Flask",
          "author": "johndoe",
          "created_at": "2025-02-18T12:00:00Z"
        },
        {
          "id": 2,
          "title": "Why Flask is great for small projects",
          "author": "janedoe",
          "created_at": "2025-02-19T14:30:00Z"
        }
      ]
    }
    ```  

- **Error Response: No Posts Found**  
  - **Status Code**: `404 Not Found`  
  - **Body**:  
    ```json
    {
      "message": "No posts found for this tag"
    }
    ```  

---

### **Search for Tags**  
Allows users to search for tags by name.  

- **Require Authentication**: ❌ No  
- **Request**  
  - **Method**: `GET`  
  - **Route Path**: `/api/tags/search?query=:search_term`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "results": [
        "Flask",
        "React",
        "Web Development"
      ]
    }
    ```  

- **Error Response: No Tags Found**  
  - **Status Code**: `404 Not Found`  
  - **Body**:  
    ```json
    {
      "message": "No tags found matching your search"
    }
    ```  
You're absolutely right! Here's the additional route for **removing tags from a post**:  

---

### **Remove Tags from a Post**  
Allows an authenticated user to remove specific tags from their own post.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `DELETE`  
  - **Route Path**: `/api/posts/:post_id/tags`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "tags": ["Flask", "React"]
    }
    ```  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Tags removed successfully",
      "tags": ["Web Development"]
    }
    ```  

- **Error Response: Invalid Tags**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "Invalid tag format",
      "errors": {
        "tags": "Each tag must be a string and cannot exceed 50 characters"
      }
    }
    ```  

- **Error Response: Unauthorized**  
  - **Status Code**: `403 Forbidden`  
  - **Body**:  
    ```json
    {
      "message": "You are not authorized to remove tags from this post"
    }
    ```  

- **Error Response: Tag Not Found on Post**  
  - **Status Code**: `404 Not Found`  
  - **Body**:  
    ```json
    {
      "message": "One or more tags were not found on this post"
    }
    ```  

## **FOLLOW ROUTES**  

### **Follow a User**  
Allows an authenticated user to follow another user.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `POST`  
  - **Route Path**: `/api/users/:user_id/follow`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Successfully followed user",
      "following": {
        "id": 2,
        "username": "janedoe"
      }
    }
    ```  

- **Error Response: Already Following**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You are already following this user"
    }
    ```  

- **Error Response: Cannot Follow Self**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You cannot follow yourself"
    }
    ```  

- **Error Response: User Not Found**  
  - **Status Code**: `404 Not Found`  
  - **Body**:  
    ```json
    {
      "message": "User not found"
    }
    ```  

---

### **Unfollow a User**  
Allows an authenticated user to unfollow another user.  

- **Require Authentication**: ✅ Yes  
- **Request**  
  - **Method**: `DELETE`  
  - **Route Path**: `/api/users/:user_id/unfollow`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "message": "Successfully unfollowed user"
    }
    ```  

- **Error Response: Not Following User**  
  - **Status Code**: `400 Bad Request`  
  - **Body**:  
    ```json
    {
      "message": "You are not following this user"
    }
    ```  

- **Error Response: User Not Found**  
  - **Status Code**: `404 Not Found`  
  - **Body**:  
    ```json
    {
      "message": "User not found"
    }
    ```  

---

### **Get List of Users a User is Following**  
Retrieves a list of users that a given user is following.  

- **Require Authentication**: ❌ No  
- **Request**  
  - **Method**: `GET`  
  - **Route Path**: `/api/users/:user_id/following`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "user_id": 1,
      "following": [
        {
          "id": 2,
          "username": "janedoe"
        },
        {
          "id": 3,
          "username": "alexsmith"
        }
      ]
    }
    ```  

- **Error Response: User Not Found**  
  - **Status Code**: `404 Not Found`  
  - **Body**:  
    ```json
    {
      "message": "User not found"
    }
    ```  

---

### **Get List of Users Following a User**  
Retrieves a list of users who are following a given user.  

- **Require Authentication**: ❌ No  
- **Request**  
  - **Method**: `GET`  
  - **Route Path**: `/api/users/:user_id/followers`  
  - **Body**: None  

- **Successful Response**  
  - **Status Code**: `200 OK`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  
    ```json
    {
      "user_id": 1,
      "followers": [
        {
          "id": 4,
          "username": "michaeljones"
        },
        {
          "id": 5,
          "username": "emilywilson"
        }
      ]
    }
    ```  

- **Error Response: User Not Found**  
  - **Status Code**: `404 Not Found`  
  - **Body**:  
    ```json
    {
      "message": "User not found"
    }
    ```  