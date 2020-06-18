# Git cheat sheet #

## Repository URLs #
* **HTTPS**: https://github.com/irecheck/irecheck.git
* **SSH**: git@github.com:irecheck/irecheck.git

## Directory Setup ##
* *git init*: initialize a directory with git.
* *git remote add origin <repositort_url>*: set remote repository.

## User setup ##
* *git config --global user.name "<name>"*: set user name.
* *git config --global user.email <email@email.em>*: set user email.
* *git commit --reset-author: commit author information.

## Add files / Commit changes ##
* *git add <filename>*: add files to the staging area.
* *git add -u <filename>*: remove deleted files from the staging area.
* *git add -A: add files to the staging area and remove deleted files.
* *git commit -m <commit string>*: commit changes.
* *git push -u origin master*: push to the remote repository.
* *git ls-tree --name-only -r HEAD*: versioned files list.

## Retrieve branch ##
* *git clone <repository_url>*: gets the git repository.
* *git fetch origin*: retrieve branch.
* *git diff origin/master*: get differences between origin and master.
* *git merge origin/master*: merge differences.

## References ##
* [Good Git tutorial](http://www.vogella.com/articles/Git/article.html)