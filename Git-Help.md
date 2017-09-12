You can use these git commands:  

**To clone github repository on local machine**  
git clone https://github.com/caprepo/importbillspoc.git  

To remove from remote repository only  
git rm --cached <filename>   
git rm --cached -r <dir_name>   
git commit -m "Removed folder from repository"   
git push origin master  

How to avoid typing username everytime    
$ git config credential.helper store  
$ git push https://github.com/caprepo/importbillspoc.git  
<username>
<password>

To get names of files that changed  
git diff --name-only origin OR  
git diff --name-only origin/master..master  

To get added files  
git diff --summary origin  

To pull the latest code  
git pull

To commit changed code  
git add .  
git commit -m "my changes"  
git push  

To force push your changes overwriting everything on git  
git push -f origin master

To revert to an older version
git log --pretty=oneline - This will give the last commits  
git reset --hard <versionnumber> -- Every commit has a version number  
mvn clean install - Ensure it compiles properly  

git rebase master - Align remote master with this version  
git checkout master - to point to local master version  
Run your application, make any changes necassary  
git add .  
git commit -m "my new changes"  
git push  

# Git Extensions
## Download and installing Git Extensions
1.	Download Git Extension  from http://sourceforge.net/projects/gitextensions/
2.	Click on download button and run the \GitExtensions244SetupComplete.msi
## Cloning the repository
1.	Start Git extensions
2.	Cloning repository(usually will clone from develop branch)
Digital banking  repository  https://github.com/caprepo/importbillspoc

Click Clone >> Click OK 

## Knowing the Current branch 
You can see the name of your current branch in a combo box in the toolbar. You can switch to another branch by choosing from the combo box list. In the commit log the current branch has an arrow head to the left of its name. If you are not currently on a branch because you have checked out a specific commit but not any particular branch then Git Extensions will show (no branch) in place of a branch name in the toolbar. This is called “Detached HEAD mode”. In Git you can refer to your current branch or commit by the special reference HEAD in place of the branch name or commit reference.

## Creating a Feature Branch 
From Commands Menu click on Create branch

Click OK

You can see the code and recent changes as below.
*The feature branch created need to committed and pushed to remote.


## Pulling the code from branches
For getting the latest code from a branch click on pull (Down arrow in the top toolbar)

## Pushing the code changes to git.
Click on commit button in the top toolbar, can see a stage and unstage options to commit and push the code.

With adding a commit message and click on commit & push button.

## Checkout a branch 
You can switch from the current branch to another branch using the checkout command. Checking out a branch sets the current branch and updates all of the source files in the working directory. Uncommitted changes in the working directory can be overwritten so it is best practice to make sure your working directory is clean by either committing or stashing any current changes before checking out a branch. If you do not clean your working directory then, in the Checkout branch dialog, you can choose between four options for your local uncommitted changes:

**Don'tchange**	Local changes will be retained if there are not conflicting changes from the branch you are checking out.

**Merge**	Performs a three-way merge between your current branch, your local changes and the branch you are checking out.

**Stash**	Your local changes are stashed and the new branch is checked out. You can retrieve your changes on the new branch with stash-pop.

**Reset**	Your local changes are discarded and the new branch is checked out. Use caution with this option as Git has no record of uncommitted changes so they cannot be retrieved.


## Deleting a branch 
Since it is common to create many branches, it is often necessary to delete branches. Most commonly you will need to delete branches on which work has finished and their contents are merged into master or your main branch. You can also delete unmerged branches when they are not needed anymore and you do not want to keep the work done in that branch.
When you delete a branch that is not yet merged, all of the commits that are in only the deleted branch will be lost. When you delete a branch that is already merged with another branch, the merged commits will not be lost because they are also part of another branch.
You can delete a branch using Delete branch from the Commands menu. If you want to delete a branch that is not merged into your current branch (HEAD in Git), you need to check the Force delete checkbox.
