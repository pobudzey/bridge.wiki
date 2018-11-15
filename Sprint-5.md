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

## As a user, I can create groups and add users to the groups.
* **SP:** 8
* **Priority:** HIgh
* **Description:** When the user is logged in and redirected to the home page, he can create a group. He should be able to add or remove other users to the group and they should have a box for personal discussion.(personal posts)
* **Tasks:**
  * Create a group
  * Add or remove users to the groups
  * Personal discussion between group members
***