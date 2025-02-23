## Introduction

The Keyhole frontend API is designed to facilitate interactions between the client-side application and the backend server. It covers various functionalities including user authentication, data fetching and manipulation, and navigation.

## Overview (TEMP)

Authentication:

Routes for Sign Up, Log In, Log Out, and session management.

Examples of requests and responses.

User Management:

Routes for getting user information, updating profile (bio), and managing followers.

Examples of requests and responses.

Posts:

Routes for creating, viewing, updating, and deleting posts.

Examples of requests and responses.

Comments:

Routes for creating, viewing, updating, and deleting comments.

Examples of requests and responses.

Communities:

Routes for creating, viewing, updating, and managing communities.

Examples of requests and responses.

Likes:

Routes for liking and unliking posts, and viewing likes on posts.

Examples of requests and responses.

Follows:

Routes for following and unfollowing users, and viewing followers and following.

Examples of requests and responses.

## Authentication 

These authentication routes handle user registration (Sign Up), logging in, logging out, and session management. The frontend communicates with the backend API to handle these authentication tasks. Each authentication route includes information about the method, endpoint, request headers, request body, and possible responses. 

### Sign Up

**Description**: Creates a new user, logs them in, and returns the user's information.

**Method**: `POST`

**Route**: `/api/session/signup`

**Request Headers**:
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "username": "generated_username",
  "password": "securepassword",
  "bio": "This is my bio"
}
```

**Successful Response**:
- **Status Code**: `201`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "user": {
    "id": 1,
    "username": "generated_username",
    "bio": "This is my bio"
  }
}
```

**Error Responses**:
- **Status Code**: `500` (User already exists)
- **Body**:

```json
{
  "message": "User already exists",
  "errors": {
    "username": "User with that username already exists"
  }
}
```

- **Status Code**: `400` (Validation errors)
- **Body**:

```json
{
  "message": "Bad Request",
  "errors": {
    "username": "Username is required",
    "password": "Password greater than four characters is required",
    "bio": "Bio must be within 150 characters"
  }
}
```

### Log In

**Description**: Logs in a user with valid credentials and returns the user's information.

**Method**: `POST`

**Route**: `/api/session/login`

**Request Headers**:
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "username": "generated_username",
  "password": "securepassword"
}
```

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "user": {
    "id": 1,
    "username": "generated_username",
    "bio": "This is my bio"
  }
}
```

**Error Responses**:
- **Status Code**: `401` (Invalid credentials)
- **Body**:

```json
{
  "message": "Invalid credentials"
}
```

- **Status Code**: `400` (Validation errors)
- **Body**:

```json
{
  "message": "Bad Request",
  "errors": {
    "username": "Username is required",
    "password": "Password is required"
  }
}
```

### Log Out

**Description**: Logs out the current user.

**Method**: `DELETE`

**Route**: `/api/session/logout`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `204` (No Content)

**Error Responses**:
- **Status Code**: `401` (Unauthorized)
- **Body**:

```json
{
  "message": "Unauthorized"
}
```

### Session Management

**Description**: Retrieves the current user's session information.

**Method**: `GET`

**Route**: `/api/session/current`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "user": {
    "id": 1,
    "username": "generated_username",
    "bio": "This is my bio"
  }
}
```

**Error Responses**:
- **Status Code**: `401` (Unauthorized)
- **Body**:

```json
{
  "message": "Unauthorized"
}
```

## User Management

### Overview

This section covers the routes used in the application for managing user information, including getting user details and updating profiles.

### Get User Information

**Description**: Retrieves the information of a specific user.

**Method**: `GET`

**Route**: `/api/users/:id`

**Request Headers**:
  - None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "user": {
    "id": 1,
    "username": "generated_username",
    "bio": "This is my bio",
    "followers": [
      {
        "id": 2,
        "username": "follower1",
        "bio": "Follower 1 bio"
      },
      {
        "id": 3,
        "username": "follower2",
        "bio": "Follower 2 bio"
      }
    ],
    "following": [
      {
        "id": 4,
        "username": "following1",
        "bio": "Following 1 bio"
      },
      {
        "id": 5,
        "username": "following2",
        "bio": "Following 2 bio"
      }
    ]
  }
}
```

**Error Responses**:
- **Status Code**: `404` (User not found)
- **Body**:

```json
{
  "message": "User not found"
}
```

### Update User Profile

**Description**: Updates the profile information of the current user.

**Method**: `PUT`

**Route**: `/api/users/:id`

**Request Headers**:
  - `Authorization`: `Bearer <token>`
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "bio": "This is my updated bio"
}
```

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "user": {
    "id": 1,
    "username": "generated_username",
    "bio": "This is my updated bio"
  }
}
```

**Error Responses**:
- **Status Code**: `400` (Validation errors)
- **Body**:

```json
{
  "message": "Bad Request",
  "errors": {
    "bio": "Bio must be within 150 characters"
  }
}
```

- **Status Code**: `401` (Unauthorized)
- **Body**:

```json
{
  "message": "Unauthorized"
}
```

### Fetch Followers

**Description**: Retrieves a list of followers for a specific user.

**Method**: `GET`

**Route**: `/api/users/:id/followers`

**Request Headers**:
  - None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "followers": [
    {
      "id": 2,
      "username": "follower1",
      "bio": "Follower 1 bio"
    },
    {
      "id": 3,
      "username": "follower2",
      "bio": "Follower 2 bio"
    }
  ]
}
```

**Error Responses**:
- **Status Code**: `404` (User not found)
- **Body**:

```json
{
  "message": "User not found"
}
```

### Fetch Following

**Description**: Retrieves a list of users that the specified user is following.

**Method**: `GET`

**Route**: `/api/users/:id/following`

**Request Headers**:
  - None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "following": [
    {
      "id": 4,
      "username": "following1",
      "bio": "Following 1 bio"
    },
    {
      "id": 5,
      "username": "following2",
      "bio": "Following 2 bio"
    }
  ]
}
```

**Error Responses**:
- **Status Code**: `404` (User not found)
- **Body**:

```json
{
  "message": "User not found"
}
```

### Follow User

**Description**: Follows a specific user.

**Method**: `POST`

**Route**: `/api/users/:id/follow`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "message": "User followed successfully"
}
```

**Error Responses**:
- **Status Code**: `404` (User not found)
- **Body**:

```json
{
  "message": "User not found"
}
```

### Unfollow User

**Description**: Unfollows a specific user.

**Method**: `POST`

**Route**: `/api/users/:id/unfollow`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "message": "User unfollowed successfully"
}
```

**Error Responses**:
- **Status Code**: `404` (User not found)
- **Body**:

```json
{
  "message": "User not found"
}
```

## Posts

This section covers the routes used in the application for creating, viewing, updating, and deleting posts. These routes allow users to interact with posts, including creating new posts, viewing existing posts, updating posts, and deleting posts.

### Get All Posts

**Description**: Retrieves a list of all posts.

**Method**: `GET`

**Route**: `/api/posts`

**Request Headers**:
  - `Content-Type`: `application/json`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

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

**Description**: Creates a new post.

**Method**: `POST`

**Route**: `/api/posts`

**Request Headers**:
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "community_id": 2,
  "content": "This is my new post"
}
```

**Successful Response**:
- **Status Code**: `201`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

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

### View Post

**Description**: Retrieves a specific post by ID.

**Method**: `GET`

**Route**: `/api/posts/:post_id`

**Request Headers**:
  - `Content-Type`: `application/json`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "post": {
    "id": 1,
    "user_id": 5,
    "community_id": 2,
    "content": "This is a sample post",
    "created_at": "2025-02-18T12:34:56Z",
    "updated_at": "2025-02-18T12:34:56Z"
  }
}
```

### View Posts in a Community

**Description**: Retrieves posts for a specific community by community ID.

**Method**: `GET`

**Route**: `/api/communities/:community_id/posts`

**Request Headers**:
  - `Content-Type`: `application/json`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "posts": [
    {
      "id": 1,
      "user_id": 5,
      "community_id": 2,
      "content": "This is a post in community 2",
      "created_at": "2025-02-18T12:34:56Z",
      "updated_at": "2025-02-18T12:34:56Z"
    }
  ]
}
```

### Update Post

**Description**: Updates an existing post.

**Method**: `PUT`

**Route**: `/api/posts/:post_id`

**Request Headers**:
  - `Authorization`: `Bearer <token>`
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "content": "This is my updated post"
}
```

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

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

### Delete Post

**Description**: Deletes a specific post by ID.

**Method**: `DELETE`

**Route**: `/api/posts/:post_id`

**Request Headers**:
  - `Authorization`: `Bearer <token>`
  - `Content-Type`: `application/json`

**Successful Response**:
- **Status Code**: `204`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**: none

## Comments

This section covers the routes used in the application for creating, viewing, updating, and deleting comments on posts.

### Get Comments for a Post

**Description**: Fetches all comments associated with a specific post.

**Method**: `GET`

**Route**: `/api/posts/:postId/comments`

**Request Headers**: None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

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

**Description**: Allows an authenticated user to create a comment on a specific post.

**Method**: `POST`

**Route**: `/api/posts/:postId/comments`

**Request Headers**:
  - `Authorization`: `Bearer <token>`
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "content": "This is my comment."
}
```

**Successful Response**:
- **Status Code**: `201`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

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

**Description**: Allows an authenticated user to update one of their comments.

**Method**: `PUT`

**Route**: `/api/comments/:commentId`

**Request Headers**:
  - `Authorization`: `Bearer <token>`
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "content": "Updated comment content."
}
```

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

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

**Description**: Allows an authenticated user to delete one of their comments.

**Method**: `DELETE`

**Route**: `/api/comments/:commentId`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `204`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**: none

## Communities

### Get All Communities

**Description**: Retrieves a list of all communities.

**Method**: `GET`

**Route**: `/api/communities`

**Request Headers**: None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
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

### Get a Single Community by ID

**Description**: Retrieves details about a specific community.

**Method**: `GET`

**Route**: `/api/communities/:community_id`

**Request Headers**: None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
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

**Error Response**:
- **Status Code**: `404` (Community Not Found)
- **Body**:

```json
{
  "message": "Community not found"
}
```

### Create a Community

**Description**: Allows an authenticated user to create a new community.

**Method**: `POST`

**Route**: `/api/communities`

**Request Headers**:
  - `Authorization`: `Bearer <token>`
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "name": "Gaming Hub",
  "description": "A community for gamers"
}
```

**Successful Response**:
- **Status Code**: `201`
- **Headers**:
  - `Content-Type`: `application/json`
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

**Error Response**:
- **Status Code**: `400` (Missing Required Fields)
- **Body**:

```json
{
  "message": "Bad Request",
  "errors": {
    "name": "Community name is required"
  }
}
```

### Update a Community

**Description**: Allows the creator of a community to update its details.

**Method**: `PUT`

**Route**: `/api/communities/:community_id`

**Request Headers**:
  - `Authorization`: `Bearer <token>`
  - `Content-Type`: `application/json`

**Request Body**:

```json
{
  "name": "Updated Community Name",
  "description": "An updated description for this community"
}
```

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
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

**Error Response**:
- **Status Code**: `403` (Not Authorized)
- **Body**:

```json
{
  "message": "You are not authorized to update this community"
}
```

### Delete a Community

**Description**: Allows the creator of a community to delete it.

**Method**: `DELETE`

**Route**: `/api/communities/:community_id`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `204`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**: None

**Error Response**:
- **Status Code**: `403` (Not Authorized)
- **Body**:

```json
{
  "message": "You are not authorized to delete this community"
}
```

### Join a Community

**Description**: Allows an authenticated user to join a community.

**Method**: `POST`

**Route**: `/api/communities/:community_id/join`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "message": "Successfully joined the community"
}
```

**Error Response**:
- **Status Code**: `400` (Already a Member)
- **Body**:

```json
{
  "message": "You are already a member of this community"
}
```

### Leave a Community

**Description**: Allows an authenticated user to leave a community.

**Method**: `DELETE`

**Route**: `/api/communities/:community_id/leave`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Body**:

```json
{
  "message": "Successfully left the community"
}
```

**Error Response**:
- **Status Code**: `400` (Not a Member)
- **Body**:

```json
{
  "message": "You are not a member of this community"
}
```

## Likes

This section covers the routes used in the application for liking and unliking posts and comments, as well as retrieving the number of likes for posts and comments.

### Get Number of Likes for a Post

**Description**: Retrieves the number of likes for a specific post.

**Method**: `GET`

**Route**: `/api/posts/:post_id/post_likes`

**Request Headers**: None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "post_likes": 12
}
```

**Error Response**:
- **Status Code**: `404` (Post not found)
- **Body**:

```json
{
  "message": "Post not found"
}
```

### Get Number of Likes for a Comment

**Description**: Retrieves the number of likes for a specific comment.

**Method**: `GET`

**Route**: `/api/comments/:comment_id/comment_likes`

**Request Headers**: None

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "comment_likes": 5
}
```

**Error Response**:
- **Status Code**: `404` (Comment not found)
- **Body**:

```json
{
  "message": "Comment not found"
}
```

### Like a Post

**Description**: Allows an authenticated user to like a post.

**Method**: `POST`

**Route**: `/api/posts/:post_id/like`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "message": "Post liked successfully",
  "post_likes": 12
}
```

**Error Response**:
- **Status Code**: `400` (Already Liked)
- **Body**:

```json
{
  "message": "You have already liked this post"
}
```

### Unlike a Post

**Description**: Allows an authenticated user to remove their like from a post.

**Method**: `DELETE`

**Route**: `/api/posts/:post_id/like`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "message": "Post unliked successfully",
  "post_likes": 11
}
```

**Error Response**:
- **Status Code**: `400` (Not Liked Yet)
- **Body**:

```json
{
  "message": "You have not liked this post"
}
```

### Like a Comment

**Description**: Allows an authenticated user to like a comment.

**Method**: `POST`

**Route**: `/api/comments/:comment_id/like`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "message": "Comment liked successfully",
  "comment_likes": 5
}
```

**Error Response**:
- **Status Code**: `400` (Already Liked)
- **Body**:

```json
{
  "message": "You have already liked this comment"
}
```

### Unlike a Comment

**Description**: Allows an authenticated user to remove their like from a comment.

**Method**: `DELETE`

**Route**: `/api/comments/:comment_id/like`

**Request Headers**:
  - `Authorization`: `Bearer <token>`

**Successful Response**:
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

```json
{
  "message": "Comment unliked successfully",
  "comment_likes": 4
}
```

**Error Response**:
- **Status Code**: `400` (Not Liked Yet)
- **Body**:

```json
{
  "message": "You have not liked this comment"
}
```