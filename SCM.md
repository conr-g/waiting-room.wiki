## Initial Project setup

Ensure that your VS code editor supports git. (Install git bash for windows)

Create a new folder and open it in VSCode. 

Open the terminal and run:

`git init`

To clone the remote repository, paste the following command in the terminal:

`git clone https://github.com/conr-g/waiting-room.git`

This will clone the code repo to your specified folder. 
Navigate to the project:

`cd waiting-room`

## Editing Code 

Prior to making any changes, set up a branch:

`git checkout -b Branch`

This will create a branch and switch to it. Run `git branch` to confirm you are on the newly created one

## Committing Code

Once you have made your changes, run `git status` to confirm which files have been created/modified.

Then run `git add .` to select all files to commit. `git status` to confirm.

Next commit the changes with `git commit -m "This is my commit message"`

Lastly we can push the code to our remote repository with `git push origin Branch`

## Code Review

Once your code is submitted (on a branch) you will see it on the github repository as a recently pushed branch:

![](https://i.imgur.com/IfEsqiF.png)

To review the code click 'Compare & Pull Request'. Here you can write comments, assign reviewers and view the diffs of the code change. Once you are satisfied with it, you can put it forward for review by clicking 'Create pull request'

Once all parties are happy with the change you can merge this branch into the master project by clicking 'Merge pull request'. 

## Remove Code

If you want to wipe what you have locally:

`git checkout .`

`git clean -f`

## Extra
Change origin URL
`git remote set-url origin https://github.com/xyz/myproj.git`

`git push -u origin master`

## Working with Branching

Submit your branch change. For someone else to pull it down:

`git checkout remotes/origin/branchname`