## As a user, I can create an account. 
* **Effort estimation:** 8 hours
* **Priority:** High
* **Description:** A user can click on the "Sign Up" button which redirects him to another page. On this page, he can fill out the necessary account creation information (username, password and email) and click on "Sign Up" once again to register. The newly created user's information will then be written to the database and the user is redirected to the Log in page.
* **Tasks:**
  * Create a front end for the sign up page ([Issue #23](https://github.com/pobudzey/bridge/issues/23))
  * Write the new user credentials to the database ([Issue #24](https://github.com/pobudzey/bridge/issues/24))
  * Create an email confirmation
## As a user, I can log in to my account.
* **Effort estimation:** 4 hours
* **Priority:** High
* **Description:** Once a user has created an account, he can log in to his account by entering his user credentials (username and password). The database is then parsed and if a matching entry is found, the user is successfully logged in and redirected to the home page. If not, a message is displayed saying that either the username is invalid or the password is incorrect.
* **Tasks:**
  * Create a front end for the login screen ([Issue #11](https://github.com/pobudzey/bridge/issues/11))
  * Connect the login screen to the database to verify the user credentials ([Issue #16](https://github.com/pobudzey/bridge/issues/16))
  * Add password hashing to avoid storing passwords in plain text ([Issue #21](https://github.com/pobudzey/bridge/issues/21))
  * Add page protection by redirecting users to the login page ([Issue #31](https://github.com/pobudzey/bridge/issues/31))
## As a user, I can create a post.
* **Effort estimation:** 8 hours
* **Priority:** High
* **Description:** On the home page, a user can enter some text in a textbox and then click on "Submit". This will display the post in a chronological list with all other user posts
* **Tasks:**
  * Create a database model for posts ([Issue #18](https://github.com/pobudzey/bridge/issues/18))
## As a user, I can comment on a post.
* **Effort estimation:** 4 hours
* **Priority:** Medium
* **Description:** Underneath each post, there is a textbox with an associated "Submit" button. A user can enter some text and click on that button which will show the comment underneath the post.

***
## Planned user stories for Sprint #3
* As a user, I can create either a teacher or a parent account.
* As a user, I can log in to my account and be redirected to a different dashboard depending on the type of my account.
* As a teacher, I can add or delete students from my class.
* As a teacher, I can privately message the parent of any student in my class.
* As a parent, I can privately message the teacher of my child.