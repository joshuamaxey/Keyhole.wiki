## Introduction

User stories are concise, user-focused descriptions of functionality that capture the needs and goals of end-users. They articulate specific requirements from the perspective of the user and dive into the details of each feature, helping us to ensure that development is driven by user needs and priorities.

Absolutely, let's update the User Stories to reflect the changes you've described. We'll focus on using modals for signing up, logging in, and the demo user functionality, as well as ensuring the logout process is clear.

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    - When I click on the Sign Up button in the Keyhole dropdown menu:
    
        - I would like to see a modal where I can enter my preferred password and a bio.
        - I would like the website to automatically generate a unique username for me.
        - I would like the website to log me in upon successful completion of the sign-up form.
        - So that I can seamlessly access the site's functionality.

    - When I enter invalid data on the sign-up form:
    
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log In

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

    - When I click on the Log In button in the Keyhole dropdown menu:
    
        - I would like to see a modal where I can enter my username and password.
        - I would like the website to log me in upon successful completion of the log-in form.
        - So that I can seamlessly access the site's functionality.

    - When I enter invalid data on the log-in form:
    
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy-to-find and clear button in the Keyhole dropdown menu to allow me to visit the site as a guest without signing up or logging in.

    - When I click on the Log in as Demo button in the Keyhole dropdown menu:
    
        - I can log in and access the site as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged-in user, I want to log out via an easy-to-find log out button in the navigation bar.

    - While on any page of the site:
    
        - I can log out of my account by clicking the Log Out button in the Keyhole dropdown menu and be redirected to the home page.
        - So that I can easily log out to keep my information secure.

## Posts

### Create Posts

- As a logged-in user, I want to be able to create a new post.

    - When I'm on the homepage:

        - I can enter the post content in the Create Post card at the top of the feed.
        - If I'm currently viewing a specific community, my post will be posted to that community; otherwise, it will be posted to the general Keyhole feed.
        - I can click the "Post" button to submit my post.
        - So that I can share my content with other users.

### View Posts

- As a user, I want to be able to view all posts.

    - When I'm on the homepage:

        - I can see a list of posts from various communities, with posts from communities I belong to shown at the top.
        - I can click on a community VIEW to filter the posts in my feed by a certain community.
        - I can click on a Post Card to shift the feed to display the Post Detail page, displaying the full content of the post and comments.
        - So that I can browse and read posts created by other users.

### Update Posts

- As a logged-in user, I want to be able to update my posts.

    - When I click on a Post Card to view the Post Detail page:

        - I can see the full content of my post, along with EDIT and DELETE buttons if I am the owner.
        - I can click the "EDIT" button to open a modal where I can modify the content of my post.
        - I can submit the form to save the changes.
        - So that I can correct any mistakes or update the post as needed.

### Delete Posts

- As a logged-in user, I want to be able to delete my posts.

    - When I click on a Post Card to view the Post Detail page:

        - I can see the full content of my post, along with EDIT and DELETE buttons if I am the owner.
        - I can click the "DELETE" button to open a modal confirming the deletion of my post.
        - I can confirm the deletion to remove the post.
        - So that I can manage and clean up my posts.

## Comments

### Create Comments

- As a logged-in user, I want to be able to create new comments on posts.

    - When I'm on the homepage and click the "COMMENT" button on a post:
    
        - I can open a modal where I can write and submit my comment.
        - So that I can share my thoughts and engage in discussions.

### View Comments

- As a user, I want to be able to view all comments on a post.

    - When I click on a Post Card to view the Post Detail page:
    
        - I can see the full content of the post, along with a list of all comments with details like content and author.
        - So that I can read the discussion around the post.

### Update Comments

- As a logged-in user, I want to be able to update my comments.

    - When I click on a Post Card to view the Post Detail page and see my comment:
    
        - I can see the full content of my comment, along with EDIT and DELETE buttons if I am the author.
        - I can click the "EDIT" button to open a modal where I can modify the content of my comment.
        - I can submit the form to save the changes.
        - So that I can correct any mistakes or update the comment as needed.

### Delete Comments

- As a logged-in user, I want to be able to delete my comments.

    - When I click on a Post Card to view the Post Detail page and see my comment:
    
        - I can see the full content of my comment, along with EDIT and DELETE buttons if I am the author.
        - I can click the "DELETE" button to open a modal confirming the deletion of my comment.
        - I can confirm the deletion to remove the comment.
        - So that I can manage and clean up my comments.

## Communities

### Create Communities

- As a logged-in user, I want to be able to create new communities.

    - When I click the "Create Community" button on the Keyhole dropdown menu:

        - I can open a modal where I can enter the community details (name, description).
        - I can submit the form to create the community.
        - So that I can build a space for like-minded users to share content.

### Join and Leave Communities

- As a logged-in user, I want to be able to join and leave communities.

    - In the Communities component:

        - I can see a list of communities with a "JOIN" button on each Community Card.
        - I can click the "JOIN" button to become a member of the community.
        - I can click the "LEAVE" button to leave the community.
        - So that I can manage my community memberships.

### View Community Posts

- As a user, I want to be able to view all posts within a community.

    - When I click the "VIEW" button on a Community Card in the Communities component:

        - The feed will be filtered to show only posts from that community, while still displaying the general feed layout.
        - The community name will be displayed in the navbar at the top of the feed, replacing "Keyhole," with an "x" button to exit the community view.
        - So that I can browse and read posts related to the community.

    - When I click on a Community Card in the Communities component:
     
        - The feed will shift to show the Community Detail page
        - On the Community Detail page, I can see the full description of the community and all of the posts in that community

### Manage Communities

- As a community creator, I want to be able to manage and moderate my community.

    - When I click on the Community Card to view the Community Detail page:

        - I can see the full description of the community, along with a list of all posts in that community.
        - If I am the owner, I can see EDIT and DELETE buttons on the Community Detail card.
        - I can click the "EDIT" button to open a modal where I can modify the community's name and description.
        - I can click the "DELETE" button to open a modal confirming the deletion of the community.
        - So that I can ensure the community remains a safe and welcoming space.

## Likes

### View Likes on Posts

- As a user, I want to be able to view the likes on a post.

    - When I click on a Post Card to view the Post Detail page:

        - I can see the number of likes and comments on the post.
        - So that I can gauge the popularity of the post.

### Like and Unlike Posts

- As a logged-in user, I want to be able to like and unlike posts.

    - When I'm viewing a post in the feed, on the Post Detail page, or in a community view:

        - I can click a "Like" button to like the post.
        - I can click an "Unlike" button to unlike the post.
        - So that I can show my appreciation for content I enjoy.

### View Likes on Comments

- As a user, I want to be able to view the likes on a comment.

    - When I click on a Post Card to view the Post Detail page:

        - I can see the comments on that post.
        - I can see the number of likes on the comments.
        - So that I can gauge the popularity of the comments.

### Like and Unlike Comments

- As a logged-in user, I want to be able to like and unlike comments.

    - When I'm viewing a comment:

        - I can click a "Like" button to like the comment.
        - I can click an "Unlike" button to unlike the comment.
        - So that I can show my appreciation for content I enjoy.


## Follows

### View Followers and Following

- As a logged-in user, I want to be able to view who I follow and who follows me.

    - When I'm on the Profile component and click on the "Following" or "Followers" button:
    
        - I can view a modal that shows a list of users I follow or a list of users who follow me.
        - So that I can manage my connections.

### Follow and Unfollow Users

- As a logged-in user, I want to be able to follow and unfollow other users.

    - When I click on another user's Icon (the circle with the initials of their username):
    
        - The feed will shift to show that user's Profile Detail page.
        - I can see the Profile Detail card for that user.
        - If it is my own profile (Current User), an edit button will be present.
        - If it is another user's profile, a follow button will be present that I can use to follow or unfollow the user.
        - So that I can stay updated on content from users I like.
