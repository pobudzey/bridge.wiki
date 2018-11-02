## As a user, I can privately message another user.
* **SP:** 5
* **Priority:** High
* **Description:** A user can navigate to another user's profile and click on a 'Message' button which will open a pop-up window. The user will then be able to compose a message and click on 'Send message' to send it. The recipient of a message is able to view all messages sent to him by clicking the 'Messages' link in the navigation bar.
* **Tasks:**
  * Extend the database to support user-to-user messaging ([Issue #50](https://github.com/pobudzey/bridge/issues/50))
  * Create the front end ('Message' button on users' profiles, 'Messages' link on the navigation bar, etc.) ([Issue #51](https://github.com/pobudzey/bridge/issues/51))
## As a user, I can post an image.
* **SP:** 3
* **Priority:** High
* **Description:**...
* **Tasks:**
  * Extend the Post database model to include the URL and the filename of the associated image ([Issue #63](https://github.com/pobudzey/bridge/issues/63))
  * Modify the front end of the post submission form to accommodate image uploading ([Issue #64](https://github.com/pobudzey/bridge/issues/64))
## As a user, I can edit my profile information.
* **SP:** 3
* **Priority:** High
* **Description:** A logged in user is able to click on a button called 'Profile' located on the navigation bar. This effectively redirects the user to his profile page where he can see information about his own profile. New information will be added such as profile picture, private message button, activity features, follow user, phone number, email, gender, date of birth and address. 
* **Tasks:**
  * Add new more detailed information for the user profile.
***

## As a user, I can like and dislike my post or another user's post.
* **SP:** 3
* **Priority:** High
* **Description:** When the user is logged in and redirected to the home page, he can like and dislike his own post or another user's post. He can like or dislike a post only once. If the user likes a post and then chooses to dislike it, the number associated with the dislike button increments to 1 and the number associated with the like button decrements from 1 to 0. This should be the case on every post.  
* **Tasks:**
  * Add a functional like/dislike button for every post.
***

## As a user, I can perform unit testing on the login and logout page.
* **SP:** 3
* **Priority:** High
* **Description:** From the terminal, by putting python tests.py, the user can perform the unit tests to make sure that the login and logout work as expected  
* **Tasks:**
  * Add unit testing for login and logout on tests.py.
***

## Planned user stories for Sprint #5
* As a user, I can search for a particular post using a keyword.
* As a user, I can sort posts by number of likes or dislikes.
* As a user, I can explore the home page with a pagination feature.

