# Creating an issue.
To create an issue, navigate to the issues table in the repository.
You can then create a new issue by pressing the green button on the right hand side of the page.
Add a title to the issue (and optional tags, assignees etc) and hit enter or the green button on the bottom of the page!

### Important !!
When naming your branch, follow the convention of : <your_name>/#<issue_number><branch_name>
## For example DwayneJohnson/#420-git-branching
This will make navigating the repository easier going forward ;)

Once you click into the newly created issue youll be able to create a branch or edit the issues details.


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

# Git adding, commiting and pushing.
As you work on your branch and hit a milestone, or a piece of progress you wish to save navigate to the terminal in your ide.
Next you want to type 
- "git add ."
This adds your changes to your local branch.

Next type 
-  "git commit -m "some message describing the commit" "
This will save your work to your working branch

Finally when you are fully done, you want to push your changes to the shared repository. Note, if you just want to save your changes along the way, just do the adding and committing. No need to push :)
- "git push"

After youve pushed you will be able to go to the github repsoity and create a pull request. This will allow you to merge your changes with the main branch. Hopefully you wont have conflicts but if you do you can reslove them on the github website. 

