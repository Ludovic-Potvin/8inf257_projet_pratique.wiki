# CheatSheet

This is a cheat sheet of all the really useful command in git:

|Commande|Description|Tips|
|---|---|---|
|git pull|pull all the difference from the origin to the local branch|If you want to reset the local branch to the origin branch check git reset section|
|git status|The most useful command in git, gives information on the status of the local branch|If git status doesn't give the right info, use the command `git fetch origin`|
|git checkout *branch name*|Localy move from a branch to another, localy is the important part, the origin will sometime be forward of your local branch and you will need to pull|when you checkout, use `git fetch origin` before to be able to auto complete branch name with tab|
|git fetch origin|used to gather locally the information from the github origin repository, it is primordial to do it a lot if you want your local repository to stay up to date with what is going on in origin|
|git branch|See a list of the local branch you currently have|Try to use git branch -d to delete unused local branch sometimes to avoid having to many branch locally|
|git branch -d *branch name*|Delete a local branch, there is no way to get it back so be cautious with this command||
|git stash|Take all unstaged change and put them onto a shelf, this is used to move between branch and commit will keeping changes in a safe spot||
|git stash pop|Put back all changes from the stash onto the current head.||
|git stash drop|Delete all changes inside the stash.||
|git rebase *branch name*|Take all the commit that were put in the current branch since its base branch and put them back onto all the commit from the *branch name*|You should always to this before doing a pull request|
|git reset --soft *commit number*|Unstaged all commit before the selected commit *this doesn't include the selected commit*|useful with git stash to move change from a branch to another|
|git reset --hard *commit number*|Unstaged and delete all commit before the selected commit in the local branch, this can be a dangerous operation|If you do this accidentally, you can pull origin to got back to where origin was, this will not always save you but will at least give you back a part of the job you did.|
|git reset --hard origin|used to brut force copie the origin from a branch, this is a really dangerous operation and is only used when the local branch is close to destroyed.|
|git log --decorate --oneline|Used to display usefull information on the current branch, especially the commit number of each commit in the branch.|Use this to see if a branch is up to date with main and to come back to older commit|
|git clean -f|Remove all untrack file from the current folder||
|git add -p|You should never use git add without -p, once started, git will show you in the command prompt one line at the time every change you did and you will need to press y or n to add them or not to the staged fill||
|git rm (*file name*)(.)|used to removed changes from the branch, . will remove all of them and *file name* will only remove the selected one.|Note that this doesn't remove staged change, so once every change you want is staged you can do git rm . safely to remove all strange changes|
|git commit -m *Commit name*|Create a new commit with all staged changes, the commit will be created locally and will need to be pushed to the origin to be accessible to everyone|you should commit at the end of everyday so your code is safe and everyone can see it|

# Git basics

## Local vs origin

Local and origin are 2 version of a stack of commit that can be updated from one to another. The origin one is accessible to everyone on the repo and the local is only available on your local machine.

### Examples

|branch name|Local|Origin|description|
|---|---|---|---|
|main|c1-c2-c3-c4|c1-c2-c3-c4-c5|In this case, the local main is 1 commit behind origin, it can be solved by using git pull|

> git pull

|branch name|Local|Origin|description|
|---|---|---|---|
|main|c1-c2-c3-c4-c5|c1-c2-c3-c4-c5|local main is now up to date with origin|

> lets say i now want to add my new feature to the origin, i put my feature in a commit an then I use git push to send it to origin.

|branch name|Local|Origin|description|
|---|---|---|---|
|main|c1-c2-c3-c4-c5-c6|c1-c2-c3-c4-c5|local main is now 1 ahead of origin|

> git push

|branch name|Local|Origin|description|
|---|---|---|---|
|main|c1-c2-c3-c4-c5-c6|c1-c2-c3-c4-c5-c6|local main is now up to date with origin|
