## As a user, I can like or dislike a post.
* **SP:** 3
* **Priority:** High
* **Description:** Each post has an associated like and dislike button. If a user clicks on the like button it will increment the number of likes and display that number. Clicking on the like button once more will unlike the post by decrementing the number of likes. Similarly, clicking on the dislike button will increment the number of dislikes and clicking on it again decrements the number of dislikes.
* **Tasks:**
  * Modify the Post database model to include the number of likes and dislikes ([Issue #75](https://github.com/pobudzey/bridge/issues/75))
  * Add a like and dislike button to each post ([Issue #76](https://github.com/pobudzey/bridge/issues/76))

## As a user, I can comment on a post.
* **SP:** 5
* **Priority:** High
* **Description:** Each post has an associated reply button (an arrow icon). Clicking on this button opens a pop-up window in which the user can compose a comment. Once the comment is submitted, the comment is displayed chronologically under the respective post.
* **Tasks:**
  * Update the database to include a one-to-many relationship between posts and comments ([Issue #78](https://github.com/pobudzey/bridge/issues/78))
  * Create the front end to allow composing a comment and displaying comments under every post ([Issue #79](https://github.com/pobudzey/bridge/issues/79))

## As a user, I can post images.
* **SP:** 3
* **Priority:** Medium
* **Description:** In addition to being able to post text as part of the post, a user can click on the 'Browse' button and select a photo from his local drive. When the post is submitted, the image is displayed inside the post, either on its own, or following the text.
* **Tasks:**
  * Update the database to include one image (optionally) to each post ([Issue #81](https://github.com/pobudzey/bridge/issues/81))
  * Create the front end to display the associated image of post and give the option of attaching an image to a post ([Issue #82](https://github.com/pobudzey/bridge/issues/82))