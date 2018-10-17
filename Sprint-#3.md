## As a user, I can create an account.
* **SP:** 5
* **Priority:** High
* **Description:** A user can click on the "Sign Up" button which redirects him to another page. On this page, he can fill out the necessary account creation information (username, password and email) and click on "Sign Up" once again to register. The newly created user's information will then be written to the database and the user is redirected to the Log in page.
* **Tasks:**
  * Create a front end for the sign up page ([Issue #23](https://github.com/pobudzey/bridge/issues/23))
  * Write the new user credentials to the database ([Issue #24](https://github.com/pobudzey/bridge/issues/24))
## As a user, I can log out of my account.
* **SP:** 2
* **Priority:** High
* **Description:** If a user is currently logged in to his account, he can click on a 'Log out' button situated on the navigation bar. This button automatically becomes a 'Log in' button the moment the user logs out.
* **Tasks:**
  * Create a dynamic Log out/Log in button in the navigation bar ([Issue #28](https://github.com/pobudzey/bridge/issues/28))
## As a user, I can create a post.
* **SP:** 3
* **Priority:** High
* **Description:** On the home page, a user can enter some text in a text box and then click on a button called 'Submit' located right under the text box. This will display the post in a chronological list with all other user posts.
* **Tasks:**
  * Create a database model for posts ([Issue #18](https://github.com/pobudzey/bridge/issues/18))
  * Create the front end for post submission on the home page ([Issue #34](https://github.com/pobudzey/bridge/issues/34))
  * Display posts in chronological order on the home page ([Issue #36](https://github.com/pobudzey/bridge/issues/36))
## As a user, I can view my profile.
* **SP:** 3
* **Priority:** High
* **Description:** A logged in user is able to click on a button called 'Profile' located on the navigation bar. This effectively redirects the user to his profile page where he can see information about his own profile.
* **Tasks:**
  * Create the front end for the user profile page ([Issue #39](https://github.com/pobudzey/bridge/issues/39))
  * Add a 'Profile' button on the navigation bar that will redirect the user to his profile ([Issue #40](https://github.com/pobudzey/bridge/issues/40))