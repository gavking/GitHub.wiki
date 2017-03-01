# Welcome to the GitHub wiki!

## Basics

* run `git` alone to see a list of commands

## Clone a repo locally

* `git clone URL`  //get the URL from GitHub


* `git init`  //initialize a new git repo in the current directory 
* `git status`  //shows currently tracked changes that can be committed
* `git add filename.ext`  //adds a single file to commit
* `git add .` or `git add -A` //adds all files in current directory to commit
* `git commit -m "message_text"`  //commit changes and give commit a description
* `git push` --to push updates to github.com
* git pull --to pull down updates from github.com

## Switch Branch - note that Master is also a branch

* git branch branch_name	//creates a branch
* git checkout branch_name //switch to using branch
* git checkout master  //switch back to master

## Add existing project to a Repo

* Create new repo in github.com
* Create a folder to hold the repo and cd into it
* git init   //initialize the local directory as a Git repo
* git add -A  //Stages all files in folder for commit, use "git reset HEAD your-file" to unstage a file
* git commit -m "message"  //commits tracked changes and preps them to be pushed to github 
* git remote add origin "Repo URL from github"  //sets the new remote
* git remote -v //verifies the new remote URL
* git push -u origin branch  //pushes changes to github to selected branch
