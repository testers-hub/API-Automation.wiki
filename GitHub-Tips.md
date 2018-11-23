> git branch  * master

How to Create a branch 
To create a branch 
From the repository, click + in the global sidebar and select Create a branch under Get to work.
From the popup that appears, select a Type (if using the Branching model), enter a Branch name and click Create.
After you create a branch, you need to check it out from your local system. Use the fetch and checkout commands that Bitbucket provides, similar to the following:

**$ git fetch && git checkout <feature>**
Make your changes locally and then add, commit, and push your changes to the <feature> branch:

**$ git add . **
**$ git commit -m "adding a change from the feature branch" **
**$ git push origin <feature>**
Click the Source page of your repository. You should see both the master and the <feature> branch in the branches dropdown. When you make commits to the feature branch, you'll see the files specific to that branch.

To create a branch locally
You can create a branch locally as long as you have a cloned version of the repo.


**$ git branch * master**
This output indicates there is a single branch, the master and the asterisk indicates it is currently active.

Create a new feature branch in the repository

**$ git branch <branch name>**
Switch to the feature branch to work on it.

**$ git checkout <branch_name>**

**Commit the change to branch:**

$ git add . 
$ git commit -m "adding a change from the feature branch"
Switch back to the master branch.

$ git checkout master
Push the feature branch to Bitbucket:

**$ git push origin <branch>**


Create a Mercurial branch
**If you want to create a Mercurial branch, you can do it locally or in Jira Software.**

Create a new feature branch in the repository.

$ hg branch <feature_branch>
Nothing changes in the working directory. The branch command tells Mercurial the branch name to use with your next commit. If you use the hg branches command, you'll see you still only have the default branch.

Edit files, add files, and commit in the working copy.

Commit your changes.
Run the hg branches command again.

$ hg branches 
 feature                     3159:6ab9a159fc43
default                     3158:5b8b05432593 (inactive)
Push the feature branch back to Bitbucket. To do so, you'll need to do a force push with hg push -f.

$ hg push --force