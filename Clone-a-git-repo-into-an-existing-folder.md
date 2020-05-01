````
git init
git remote add origin git@github.com:username/repo.git #to use username and password, use https url
git fetch
git reset origin/master  # this is required if files in the non-empty directory are in the repo

# git thinks all files are deleted, this reverts the state of the repo to HEAD.
# WARNING: any local changes to the files will be lost.
git reset --hard HEAD
````

More info here https://stackoverflow.com/questions/2411031/how-do-i-clone-into-a-non-empty-directory