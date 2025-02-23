## Redux and State Management

Redux is a state management library that helps manage the state of our application. By maintaining a well-defined and predictable state shape, we ensure that our application stays organized, scalable, and easy to debug. In Keyhole, our state is divided into different slices of state. Each is responsible for a specific part of the application.

## Initial State

Our initial state is structured into three main slices: session, entities, and UI.

### Session

The session state stores information about the current logged-in user.

### Entities

The entities state contains the main entities in the application. Each entity is stored as an object wherein the keys are entity IDs and the values are the entity data.

### UI

The UI state stores information related to the user interface, such as loading states and error messages.

## Example State Object

```js
const initialState = {
  session: {
    user: null,
  },
  entities: {
    users: {},
    posts: {},
    comments: {},
    communities: {},
    postLikes: {},
    commentLikes: {},
    follows: {},
    communityMembers: {},
  },
  ui: {
    loading: false,
    error: null,
  }
};

const state = {
  session: {
    user: 1,
  },
  entities: {
    users: {
      1: {
        id: 1,
        username: "johndoe",
        bio: "This is my bio",
        createdAt: "2025-01-23T12:00:00",
        updatedAt: "2025-01-23T12:00:00",
      },
      2: {
        id: 2,
        username: "janesmith",
        bio: "This is Jane's bio",
        createdAt: "2025-01-23T12:10:00",
        updatedAt: "2025-01-23T12:00:00",
      },
    },
    posts: {
      1: {
        id: 1,
        userId: 1,
        communityId: 1,
        content: "This is a post",
        createdAt: "2025-02-19T12:00:00Z",
        updatedAt: "2025-02-19T12:00:00Z",
        postLikes: 12, // Including postLikes count directly in the post object for convenience
        commentCount: 5 // Including commentCount directly in the post object for convenience
      },
    },
    comments: {
      1: {
        id: 1,
        postId: 1,
        userId: 3,
        content: "This was a great post!",
        createdAt: "2025-02-19T13:00:00",
        updatedAt: "2025-02-19T13:10:00",
        commentLikes: 5 // Including commentLikes count directly in the comment object for convenience
      },
    },
    communities: {
      1: {
        id: 1,
        name: "Tech Enthusiasts",
        description: "A community for tech lovers",
        creatorId: 1,
        createdAt: "2025-01-23T12:10:00",
        updatedAt: "2025-01-23T12:20:00",
        members: [1, 2],
      },
    },
    postLikes: {
      1: { id: 1, postId: 1, userId: 1, createdAt: "2025-02-19T12:15:00Z" },
    },
    commentLikes: {
      1: { id: 1, commentId: 1, userId: 2, createdAt: "2025-02-19T12:25:00Z" },
    },
    follows: {
      1: { id: 1, followerId: 1, followedId: 2, createdAt: "2025-02-19T12:20:00Z" },
    },
    communityMembers: {
      1: { id: 1, communityId: 1, userId: 1, joinedAt: "2025-01-23T12:10:00" },
      2: { id: 2, communityId: 1, userId: 2, joinedAt: "2025-01-23T12:15:00" },
    },
  },
  ui: {
    loading: false,
    error: null,
  }
};
```