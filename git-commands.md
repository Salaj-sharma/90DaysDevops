setup
->create any directory
Initialize the git -> git init
create env files git config --global user.name "Name"
git config --global user.email "email"
git config --list
create and edit the file vim filename.txt
vim filename.txt
Insert any data
git status
git add filename
git status
git commit -m "Message" filename
git status => Show the status of the branch
git log => It will show all the commit happens with the filename commit Id and commit message
git log filename => It will show all the logs related to that file
git diff => It will show the difference b/w last commit and current working directory
git checkout -b branchname => It will create the branch and switch to that branch
git branch branchname => It will just create the branch
git switch branchname => It will switch to the branch
git branch -d branchname => It will delete the branch
ssh-keygen
copy the public key
past the public key in github
check connection by ssh -T git@github.com
git remote add origin < URL Copied>
git push -u origin branchname

In this task now we are going to learn about git merge
git merge
git stash
git rebase

