## Glossary
**1. Account Information :** A user’s personal data such as name, email, username, location, birthday etc.  
**2. Admin :** A user of the system that organizes and manages other users’ activities.  
**3. Banning :** Prohibiting a user’s access to the system.  
**4. Blocking :** Event that represents a user(blocker) prohibiting another user’s(blocked) interaction to herself.  
**5. Caption :** A title or a brief explanatory text.  
**6. Comment :** Messages that users leave to a post.  
**7. Downtime :** Time during when the system is unavailable for use.  
**8. Email :** A Message that is sent from a computer user to other user or users via a network electronically.  
**9. Failure :** An unsuccessful event in the system.  
**10. Follow :** Where a user chooses to see another user's or location's posts in feed.  
**11. Guest :** A person in the system that has not logged in.  
**12. HTTPS :** Stands for Hypertext Transfer Protocol Secure.  
**13. Like :** A user showing their approval to another user’s activity.  
**14. Location :** A real place in the world that has been added to the system.  
**15. Maintenance :** A scheduled event that is for keeping the system in a good condition.  
**16. Mute :** A user disabling the notifications of a user or a place.  
**17. Notification :** A message sent by the system to a user.  
**18. Notifications Box :** Where all the notifications are kept together.  
**19. Password :** A character string that enables a user to login.   
**20. Pinning :** The way of highlighting the desired content by user.  
**21. Post :** Social media content that is uploaded the system such as photo, video, or story.  
**22. Privacy Policy :** Legal document that states how the system discloses the usage of data gathered from users. 
**23. Private Account:** Only followers who the account approves can see its profile and posts.  
**24. Profile :** It is a unique page for each users showing their personal information.  
**25. Public Account:** Anyone can see the account’s post.  
**26. Recommendation :** Recommending the other users or locations according to user’s interests.  
**27. Reply :** A function that allows the user to respond to a comment or a reply.  
**28. Report :** Reporting any content that is in violations of the our Terms of Use.  
**29. Search :** Trying to find a location, user or a post.  
**30. Semantic Search :** Searching process with understanding a searcher’s intent through contextual meaning.    
**31. System:** Software of the product.  
**32. Tag :** Keyword added to a social media post to categorize content.  
**33. Terms of Use :**  The legal agreements that clarifies the legal obligations of the user, which is declared by service provider, in case of using the service.  
**34. User :** Whoever has an account with which a user can successfully login to the system.  
**35. Username :** A character string that identify a user.  

## 1. Functional Requirements

### **1.1 User Requirements**
- #### **1.1.1 Profile**
    - **1.1.1.1** Users shall be able to hide their profile from other users. 
    - **1.1.1.2** The profile visibility of users shall be public in default.
    - **1.1.1.3** Users shall be able to view, edit any of their personal information (email, username and name, location, birthday if provided). 
    - **1.1.1.4** Users shall be able to view the posts that they posted, liked, commented and saved.
    - **1.1.1.5** Users shall be able to see users that they follow and are followed by.
    - **1.1.1.6** Users shall be able to see locations that they follow.
    - **1.1.1.7** Users shall be able to delete their accounts.

- #### **1.1.2 Posting**
    - **1.1.2.1** Users shall be able to create posts with a photo or video.
    - **1.1.2.2** Users shall be able to add tags and captions to their posts.
    - **1.1.2.3** Users shall be able to specify time in their posts to declare when the photo or video in the post is filmed.
    - **1.1.2.4** Users shall be able to edit and delete their own posts.
    - **1.1.2.5** Users shall be able to like the post of their followings.
    - **1.1.2.6** Users shall be able to comment on the post of their followings.
    - **1.1.2.7** Users should be able to save the posts of their followings.
    - **1.1.2.8** Users shall be able to review likes and comments of their own posts.
    - **1.1.2.9** Users should be able pin comments made to their own posts to the top.
    - **1.1.2.10** Users shall be able to delete comments made to their own posts.
    - **1.1.2.11** Users shall be able to reply comments made by other users.

- #### **1.1.3  User to User Interaction**
    - **1.1.3.1** Users shall be able to review the posts of their following accounts.
    - **1.1.3.2** Users shall be able to report other users for inappropriate posts, comments or profile.
    - **1.1.3.3** Users shall be able to block other users to cut off all communication ways with them.
    - **1.1.3.4** Blocked users shall not able to send and receive messages to/from users who blocked them.
    - **1.1.3.5** Blocked users shall not able to see the profiles and posts of a user who blocked them.
    - **1.1.3.6** Users should be able to mute other users to not get a notification about their actions.
    - **1.1.3.7** Users shall be able to follow other users.
    - **1.1.3.8** Users shall be able to unfollow other users.
    - **1.1.3.9** Users should be able to follow specific locations.
    - **1.1.3.10** Users should be able to unfollow specific locations.
    - **1.1.3.11** Users shall be able to see, like and comment on the posts that other users that they follow or users that have public profile have created.
    - **1.1.3.12** Users should be able to see the liked posts and comments of other users that they follow or users that have public profile.
    - **1.1.3.13** Users shall be able to see the followers and followings of other users that they follow or users that have public profile.
    - **1.1.3.14** Users shall be able to see the locations that is followed by other users that they follow or users that have public profile.

- #### **1.1.4 Searching**
    - **1.1.4.1** Users shall be able search other users by their username and locations by their name.
    - **1.1.4.2** Users shall be able to do semantic search by using tags.
    - **1.1.4.3** Users shall be able to filter the posts that were shared from a location by time.

- #### **1.1.5 Recommendation**
    - **1.1.5.1** Users shall be able to view recommended locations based on their system activity and current location. 

- #### **1.1.6 Communication**
    - **1.1.6.1** Users shall be able send/receive messages, photos and posts _to/from_ other users or admins using Direct Message (DM) box.
    - **1.1.6.2** Users shall be able to share their or public users’ posts in other social media applications.

### **1.2 Guest Requirements**
- **1.2.1** Guests shall be able to create a new account by choosing a password (email confirmation) and providing email, username (_name_, _location_, _birthday_ optionally).
- **1.2.2** Guests shall be able to login to the system by entering username and password if they already have an account.
- **1.2.3** Guests shall be able to search and view locations, shall not be able to search or view users.

### **1.3 Admin Requirements**
- **1.3.1** Admins shall be able to login to the system by entering username and password.
- **1.3.2** Admins shall be able to review any content that is reported by users.
- **1.3.3** Admins shall be able to filter reported contents for the types of posts, comments, captions, tags and locations.  
- **1.3.4** Admins shall be able to ban any account in the application permanently or temporarily.    
- **1.3.5** Admins shall be able to remove the ban on the users' account that is banned.   
- **1.3.6** Admins shall be able to delete any of the these :
    - posts
    - comments
    - captions
    - tags
    - locations
- **1.3.7** Admins shall be able to see deleted contents by admins.  
- **1.3.8** Admins shall be able to undelete any content that is deleted by admins. 
- **1.3.9** Admins shall be able to use any search functions that are used by users.   

  

### **1.4 System Requirements**
- **1.4.1 Sign Up**
    - **1.4.1.1** System shall require e-mail confirmation after sign-up.
    - **1.4.1.2** System shall not allow multiple registration with the same e-mail.

- **1.4.2 Login**
    - **1.4.2.1** System shall require a password and a unique username to login.
    - **1.4.2.2** The password shall be at least 8 characters.
    - **1.4.2.3** The password shall consist of alphanumeric characters.
    - **1.4.2.4** The username shall consist of alphanumeric characters.

- **1.4.3 Recommendation**
    - **1.4.3.1** The system should recommend posts and locations to users according to their activity on the system and their current locations.

- **1.4.4 Notifications**
    - **1.4.4.1** The system shall support a notification mechanism.
    - **1.4.4.2** The system shall notify the user if the following events occur via notification box.
        - **1.4.4.2.1** Any activity that happened on the user’s post
            - **1.4.4.2.1.1** Post is liked
            - **1.4.4.2.1.2** Post is commented
            - **1.4.4.2.1.2** A comment on the post is replied
        - **1.4.4.2.2** Any activity that happened on the user profile
            - **1.4.4.2.2.1** The user is followed
            - **1.4.4.2.2.2** The private user gets following request
            - **1.4.4.2.2.3** The user following request gets accepted

- **1.4.5 Locations**
    - **1.4.5.1** The system should allow users to create location pages.
    - **1.4.5.2** The system shall provide filtering location posts based on their time information to users.

## 2. Nonfunctional Requirements

- ### **2.1 Portability**
	- **2.1.1** The system shall have an Android application and a web page.
- ### **2.2 Accessibility**
	- **2.2.1** Language of the Android application and we page shall be English.
- ### **2.3 Performance**
	- **2.3.1**  The system response should be in 3 second.
	- **2.3.2**  The system should handle 500 requests per second.
	- **2.3.3** The system’s Android application size should be less than 200 MB.
- ### **2.4 Reliability**
	- **2.4.1** The system shall go down for maintenance once a month.
	- **2.4.2** The maintenance shall not take more than 30 minutes.
	- **2.4.3**  Rest of time, downtime should be less than %1 for failures.
- ### **2.5 Security**
	- **2.5.1** The passwords shall be kept encrypted in database.
	- **2.5.2** The web application shall only be accessed by HTTPS protocol.
- ### **2.6 Legal and Ethical Issues**
	- **2.6.1** Any data collected from users shall be used according to [KVKK](https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5) and [GDPR](https://gdpr-info.eu).
	- **2.6.2** New users shall accept  "Terms of Use" and "Privacy Policy".
- ### **2.7 Implementation**
	- **2.7.1** The system shall use W3C standards and W3C Activity Streams Protocol for subscriptions and notifications.
	- **2.7.2** The tagging system should be supported with Wikidata.org.
- ### **2.8 Robustness**
	- **2.8.1** System should restart the application in 45 minutes after failure.
	- **2.8.2** Server admins should restart application manually in big failures.
	- **2.8.3** Restart after big failures should take up to 4-5 hours.
	- **2.8.4** Less than %2 of events/features should cause system failure.