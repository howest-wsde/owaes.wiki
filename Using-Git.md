# Committing changes
Making changes to the repository is one thing but the other is to share your changes with your collaborators. This will take you through the necessary steps to publish your changes on Github.<br>

After making changes to the repository you will need to stage them.<br>
`git add <file>` (if you want to choose the files you want to commit)<br>
`git add <file> -f` (if you want to be able to commit ignored files)<br>
`git add .` (the dot is to stage every changed file)<br>
`git add . -f` (this will add every changed file and inclusive ignored files)<br>

There is one exception about staging changes, and that is when you delete files.<br>
You can make use of `git rm` to delete your files, because it deletes and stages the changes at the same time.<br>
If you made a mistake you can still recover by first unstaging your changes and then using `git checkout`.<br>

`git checkout -- <file>` (will undo file changes)<br>

A little advice is using as much as possible `git status` because it shows in what state your repository currently is.

`git rm <file>` (removes/stages deleted files)<br>
`git rm <file> -r` (removes/stages deleted directories and everything inside)<br>

`git reset HEAD <file>` (unstage chosen files)<br>
`git reset HEAD` (unstage all files)<br>

After staging you can commit your changes.<br>
`git commit`<br>

You can edit the commit message and you can add extra files if your commit was incomplete.<br>
`git add ...`<br>
`git commit --amend`<br>

You can undo your commit and unstage your committed changes.<br>
`git reset HEAD~`<br>

Push your commits in the upstream.<br>
`git push`<br>

You can revert commits if mistakes were pushed.<br>
`git revert <commit hash>`<br>
Commit hashes can be found on Github or with `git log`.<br>

Note:<br>
Each time you execute `git commit` an editor will be prompt where you can write your commit message.<br>

The very first time you commit, you will be given the opportunity to change your committer information.<br>

`git config --global user.name "Your Name"`<br>
`git config --global user.email you@example.com`<br>

When this is done you can modify your previous commit to apply the new author.<br>
`git commit --amend --reset-author`

# Merging branches and resolving conflicts
How to merge branches and manually resolve conflicts.<br>

Merging branches can be done on Github the same way as making pull requests.<br>
Practical information: https://help.github.com/articles/creating-a-pull-request/<br>

Conflicts happens while merging or pulling changes.<br>

Example of a conflict:<br>
![Conflicted file](images/conflict-file.png)

Everything between "<<<<<<<" and "========" are your current changes and everything between "======" and ">>>>>>>" are the changes that failed to merge.<br>

Following commands can help you resolve your conflicts.<br>
`git log` <= shows the log of commits<br>
`git show COMMIT_HASH` <= shows what changes were made in a given commit<br>
`git diff` <= current changes you have made in the repository<br>
`git mergetool` <= fix a conflict (with system's default graphical diff tool)

Alternative:<br>
Merge 0-work into 1-dev.<br>

`git checkout 1-dev`<br>
`git merge 0-work`

# Creating a new branch
If you want a public branch go on Github click where you switch branches, write the name of your branch and press ENTER key.<br>

You can also make branches on your local repository first. For instance if you are working on something and you don't want to merge yet.<br>
`git branch <name>`<br>
`git checkout <branch>`<br>

Or combine previous commands:<br>
`git checkout -b <branch>`<br>

# Push a brand new branch
`git push <remote> <branch>`<br>

# Update local repository
`git fetch` <= loads changes from the upstream<br>
`git pull` <= downloads and applies the changes to your local repository
