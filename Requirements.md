## Glossary

## 1. Functional Requirements
### **1.1 Guest Requirements**
- **1.1.1** Guests shall be able to create a new account by choosing a password (email confirmation) and providing email, username (_name_, _location_, _birthday_ optionally).
- **1.1.2** Guests shall be able to login to the system by entering username and password if they already have an account.
- **1.1.3** Guests shall be able to search and view locations, shall not be able to search or view users.

### **1.2 User Requirements**
- #### **1.2.1 Profile**
    - **1.2.1.1** Users shall be able to hide their profile from other users. The profile visibility shall be public in default.
    - **1.2.1.2** Users shall be able to view, edit any of their personal information
    - **1.2.1.3** Users shall be able to view the posts that they posted, liked and commented.
    - **1.2.1.4** Users shall be able to see users that they follow and are followed by.
    - **1.2.1.5** Users shall be able to delete their accounts.

- #### **1.2.2 Searching**
    - **1.2.2.1** Users shall be able search other users and locations by their username.
    - **1.2.2.2** Users shall be able to view recommended or nearby locations. 
    - **1.2.2.3** Users shall be able to do semantic search by using tags.

- #### **1.2.3 Communication**
    - **1.2.3.1** Users shall be able send/receive messages, photos and posts _to/from_ other users or admins using Direct Message (DM) box.
    - **1.2.3.2** Users shall be able to share their or public users’ posts in other social media applications.


- #### **1.2.4  User to User Interaction**
    - **1.2.4.1** Users shall be able to review the posts of their following accounts.
    - **1.2.4.2** Users shall be able to report other users for inappropriate posts, comments or profile.
    - **1.2.4.3** Users shall be able to block other users to cut off all communication ways with them.
    - **1.2.4.4** Blocked users shall not able to send and receive messages to/from users who blocked them.
    - **1.2.4.5** Blocked users shall not able to see the profiles and posts of a user who blocked them.
    - **1.2.4.6** Users should be able to mute other users to not get a notification about their actions.
    - **1.2.4.7** Users shall be able to follow other users.
    - **1.2.4.8** Users shall be able to unfollow other users.
    - **1.2.4.9** Users should be able to follow specific places.
    - **1.2.4.10** Users should be able to unfollow specific places.
    - **1.2.4.11** Users shall be able to see, like and comment on the posts that other users that they follow or users that have public profile have created.
    - **1.2.4.12** Users should be able to see the liked posts and comments of other users that they follow or users that have public profile.
    - **1.2.4.13** Users shall be able to see the followers and followings of other users that they follow or users that have public profile.
    - **1.2.4.14** Users shall be able to see the places that is followed by other users that they follow or users that have public profile.

- #### **1.2.5 Posting**
    - **1.2.5.1** Users shall be able to create posts with a photo or video.
    - **1.2.5.2** Users shall be able to add tags and captions to their posts..
    - **1.2.5.3** Users shall be able to edit and delete their own posts.
    - **1.2.5.4** Users shall be able to like the post of their followings.
    - **1.2.5.5** Users shall be able to comment on the post of their followings.
    - **1.2.5.6** Users should be able to save the posts of their followings.
    - **1.2.5.7** Users shall be able to review likes and comments of their own posts.
    - **1.2.5.8** Users should be able pin comments made to their own posts to the top.
    - **1.2.5.9** Users shall be able to delete comments made to their own posts.
    - **1.2.5.10** Users shall be able to reply comments made by other users.

- ### **1.3 Admin Requirements**
    - **1.3.1** Admins shall be able to do anything users can do.
    - **1.3.2** Admins shall be able to ban any account in the application permanently.
    - **1.3.3** Admins shall be able to delete any of the these :
        - posts
        - comments
        - captions
        - tags
        - places

### **1.4 System Requirements**
- **1.4.1** System shall require e-mail confirmation after sign-up.
    - **1.4.1.1** System shall not allow multiple registration with the same e-mail.

- **1.4.2** System shall require a password and a unique username to login.
    - **1.4.2.1** The password shall be at least 8 characters.
    - **1.4.2.2** The password shall consist of Latin alphabet and numbers.
    - **1.4.2.3** The username shall consist of Latin alphabet and numbers.
         
- **1.4.3** Recommendation
    - **1.4.3.1** The system should recommend posts and places to users according to their activity on the system and their current locations.

- **1.4.4** Notifications
    - **1.4.4.1** The system shall support a notification mechanism.
    - **1.4.4.2** The system shall notify the user if the following events occur via notification box.
        - **1.4.4.2.1** Any activity that happened on the user’s post
            - **1.4.4.2.1.1** Post is liked
            - **1.4.4.2.1.2** Post is commented
            - **1.4.4.2.1.2** A comment on the post is replied
        - **1.4.4.2.2** Any activity that happened on the user profile
            - **1.4.4.2.2.1** The user is followed
            - **1.4.4.2.2.2** The private user gets following request
            - **1.4.4.2.2.2** The user following request gets accepted

## 2. Nonfunctional Requirements