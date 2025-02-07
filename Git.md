# Git branching 
When yous go to start on one of the issues on GitHub, make sure you create a branch and checkout locally (in your IDE, eclipse, vscode etc ..) by clicking the "create a branch" button on the issues page, and then copy and pasting the text into the IDEs terminal that appears after you click the Green Create branch button. (With the "checkout locally setting" on)


youll get a popup with your branches name. click the copy button on the righthand side of this popup!

### !! Important !!
make sure that you are on your local "main" branch first.
this may mean that youll have to checkout of the branch youre working on. If so, make sure to "git add ." and " git commit -m <some text about what youve done>".
furthermore, if you want to start to push your changes to the repo, you can "git push" your changes to the remote branch. You may then start a pull request to begin to merge your changes with the repos main. 

+ you can also use "git remote -v" to make sure youre connected to the repository - should be  https://github.com/SwEng-UCM/the-boys-are-jack-in-town 
+ "git branch" to check which branch youre currently on
+ "git checkout <branch_name>" is used to move between branches