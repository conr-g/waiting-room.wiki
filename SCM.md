## Initial Project setup

Ensure that your VS code editor supports git. 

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

Once your code is submitted you will see it on the github repository: