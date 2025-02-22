## Introduction

These wireframes provide an overview of the structure and layout of Keyhole's frontend pages and components. Our goal is to create a clear and intuitive user experience by designing a minimalist interface that is easy to navigate and interact with. This documentation will guide you through the different sections, highlighting key functionalities. 

## Homepage

* Main Feed
* Communities
* Profile

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/17da3407-f741-4262-a0a9-81322f7f25e8" />

### Keyhole Homepage Functionality

**Overview:**
Keyhole is designed to be a truly 'single-page' application, ensuring a seamless and user-friendly experience. The Homepage includes three primary components: the Feed, Communities, and Profile. These components work together to provide users with easy access to posts, communities, and their own profile information.

### Components:

#### 1. Feed:
- **Purpose**: Displays posts from Keyhole users.
- **Default Behavior**: Posts from communities the user belongs to are shown at the top of the feed, followed by other posts.
- **Interactions**:
  - **LIKE and COMMENT Buttons**: Users can like or comment on any post in the feed.
  - **Post Card**: Clicking on a Post Card changes the feed to display that Post Detail Page.
  - **Community 'VIEW' Button**: Clicking this filters the feed to show posts belonging to that community only.

#### 2. Communities:
- **Purpose**: Shows a list of Keyhole communities.
- **Default Behavior**: Communities the user belongs to are shown at the top of the list for easier access.
- **Interactions**:
  - **VIEW Button**: Filters the feed by the selected community.
  - **Community Card**: Clicking on the card itself changes the feed to show that community's detail page.
  - **JOIN Button**: Users can join or leave a community.

#### 3. Profile:
- **Purpose**: Displays the current user's information.
- **Content**:
  - **Icon and Name**: Shows the user's profile icon and name.
  - **Bio Preview**: A brief preview of the user's bio.
  - **Statistics**: Displays follower and following counts.
  - **Edit Button**: Allows the user to edit their bio.

### Navigation:
- **Nav Bar**:
  - **Community Name**: If a community view has been selected, that community's name is shown on the Nav
  - **Keyhole Logo**: Displays "Keyhole" over the general feed if no community view has been selected.
  - **Exit Community View**: An 'x' button at the top left corner of the nav exits the community view and returns to the general feed.
  - **Dropdown Menu**:
    - **Not Logged In**: Options to log in or sign up.
    - **Logged In**: Options to log out or create a community.

### Summary:
The Keyhole homepage is designed to provide a consistent and intuitive user experience, allowing users to easily navigate between posts, communities, and profile details without leaving the main page. The single-page application approach enhances performance and ensures seamless interactions.


## Post Detail

> Clicking on a Post Card will shift the feed to display the Post Detail page. The Post Detail page provides a full view of the content of the post, including the number of likes and comments. Comments related to the post will be displayed beneath the post. If the post belongs to the current user, EDIT and DELETE buttons will also be present, allowing the user to modify or remove their post.

* Post Detail
* Communities
* Profile

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/7d71abcb-f04e-4043-bc50-28a3f47bd1dc" />

## Community Detail

> Clicking the 'VIEW' button on one of the community cards will apply a community filter to the feed, but will not navigate to that community's detail page. While on a specific 'community view,' users will still see their feed, including the Create Post Card, but the feed will only show posts from that community. Any posts created during this view will be posted to that community. To view a Community Detail Page, users can click the Community Card itself.

* Community Detail
* Communities
* Profile

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/643dc077-7241-4085-af0a-e7b8d2f884da" />

## Profile Detail

> When a user clicks on their own Profile Card or the Profile Icon of another user, the feed will shift to display the Profile Detail page. This view shows the user's full bio, profile icon, name, and statistics (followers and following count). If the profile belongs to the current user, an EDIT button will be available to allow them to modify their bio. Below the Profile Detail card, a list of the selected user's posts will be displayed. If the user is viewing their own Profile Detail page, they will see an EDIT button on the Profile Detail car. If they're viewing another user's Profile Detail page, they will see a FOLLOW / UNFOLLOW button instead. 

* Profile Detail
* Communities
* Profile

### Current User

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/6d620f89-7a5d-47dc-b1d9-f49b7235b1e9" />

### Another User

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/fa594a97-fb73-4a68-8634-a5c493b74df4" />

## Modals

> Most of the create, edit, and delete functionalities within the Keyhole application are handled using modals. These functionalities include signing up and logging in, creating a comment or community, editing a post, comment, community, or the user's bio, and deleting a post, comment, or community. Creating posts is managed by the Create Post card on the main feed, so there is no modal for post creation. Logging out is handled with a single click of the LOG OUT button, so there is no modal involved.

### Login and Signup

> Note that the only parameters required for signup and login are username and password. Username is generated automatically, so password is the only parameter that the user is actually required to enter.

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/37f67587-d155-43a8-805d-66ffbd163c0b" />

### Create a Comment or Community

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/1ad4fb73-0c4e-4ab2-8cc2-c39a7630ffd4" />

### Edit Post, Comment, Community, or Profile (bio)

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/e4aa0265-3252-4b5e-ac27-28e29f18927a" />

### Delete Post, Comment, or Community

<img width="1246" alt="image" src="https://github.com/user-attachments/assets/83333c36-5c5d-4c25-b495-cb7ef3e8853d" />

