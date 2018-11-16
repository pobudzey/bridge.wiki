## As a user, I can create a group.
* **SP:** 8
* **Priority:** High
* **Description:** On the left side of the front page, a list of groups the user belongs to is displayed. A plus sign button is present which allows the creation of a group through a pop-up window. Clicking on a particular group redirects the user to the group page where the user is presented with a tab menu, allowing him to navigate through the various content groups (Discussion, Members, About, Settings).
* **Tasks:**
  * Extend the database to support groups ([Issue #69](https://github.com/pobudzey/bridge/issues/69))
  * Create the front end to accommodate group creation and the main functionalities of groups (display of group posts, adding/removing members, etc.) ([Issue #70](https://github.com/pobudzey/bridge/issues/70))
## As a user, I can post an image.
* **SP:** 3
* **Priority:** High
* **Description:**...
* **Tasks:**
  * Extend the Post database model to include the URL and the filename of the associated image ([Issue #63](https://github.com/pobudzey/bridge/issues/63))
  * Modify the front end of the post submission form to accommodate image uploading ([Issue #64](https://github.com/pobudzey/bridge/issues/64))

## As a user, I can like and dislike my post or another user's post.
* **SP:** 3
* **Priority:** High
* **Description:** When the user is logged in and redirected to the home page, he can like and dislike his own post or another user's post. He can like or dislike a post only once. If the user likes a post and then chooses to dislike it, the number associated with the dislike button increments to 1 and the number associated with the like button decrements from 1 to 0. This should be the case on every post.  
* **Tasks:**
  * Add a functional like/dislike button for every post.
***

## ER Model (as of commit #553b55d)
![er_model 1](https://user-images.githubusercontent.com/43392224/48583438-24fd1f00-e8f5-11e8-8388-8f169a3993b5.png)
***
## Plan for Sprint #6
* Finished all uncompleted features before the demo
* Add pagination (to avoid scrolling through long lists of posts)
* Ability to tag users in posts (the tagged user must receive an notification)
