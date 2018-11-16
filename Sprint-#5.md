## As a user, I can create a group.
* **SP:** 8
* **Priority:** High
* **Description:** On the left side of the front page, a list of groups the user belongs to is displayed. A plus sign button is present which allows the creation of a group through a pop-up window. Clicking on a particular group redirects the user to the group page where the user is presented with a tab menu, allowing him to navigate through the various content groups (Discussion, Members, About, Settings).
* **Tasks:**
  * Extend the database to support groups ([Issue #69](https://github.com/pobudzey/bridge/issues/69))
  * Create the front end to accommodate group creation and the main functionalities of groups (display of group posts, adding/removing members, etc.) ([Issue #70](https://github.com/pobudzey/bridge/issues/70))
***
## ER Model
![er_model 1](https://user-images.githubusercontent.com/43392224/48583438-24fd1f00-e8f5-11e8-8388-8f169a3993b5.png)
***
## Plan for Sprint #6
* Finished all uncompleted features before the demo
* Add pagination (to avoid scrolling through long lists of posts)
* Ability to tag users in posts (the tagged user must receive an notification)
