## Details
Date: 29/09/2018

Time: 11:30 am to 1:00 pm

Members present: Maxim, Badreddine, Marc and Jesse

Type: Video
## Objectives
* Determine what will be our exact git workflow
* Make an initial pull request
## Notes
* Added a branch protection rule that requires 3 team members to review and approve a pull request before it is merged to the master branch
* Established a consistent way of contributing to the project
* Made a [pull request](https://github.com/pobudzey/bridge/pull/1) that was approved by the other team members
## If someone wants to develop a feature
Get the most recent version of the master branch on Github.

`$ git pull origin master`

Create a new branch.

`$ git branch newBranch`

Switch to the specified branch.

`$ git checkout newBranch`

Make the necessary code changes. Then, add and commit them.

`$ git add -A`

`$ git commit -m "New feature added"`

Make sure no changes were made to the master branch during the time you spent coding the feature.

`$ git checkout master`

`$ git pull origin master`

If no changes were made, we can now push the branch to the remote repository on Github.

`$ git checkout newBranch`

`$ git push origin newBranch`

You can now make a pull request on Github. Once the pull request has been reviewed and approved by the three other team members, the "Merge pull request" button will become green and you can click it to merge the newBranch with the master branch. Make sure to also click on "Delete branch" on Github and delete the branch you created locally with the following command.

`$ git branch -d newBranch`

Update your local repository with the recently merged master branch.

`$ git pull origin master`






