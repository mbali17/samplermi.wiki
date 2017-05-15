* step 1: Use the following command to initialize local repository
    git init 
    this creates the repository locally but has no idea about the remote.

* Step 2:Create repository on GitHub

* Step 3:Commit the files that are to staged to commit

* step 4:Use the following command to setup tracking for the remote git remote add origin URL_OF_THE_NEWLY_CREATED_REPO and use the following command to verify the changes git remote -v

* step 5:Now setup the remote tracking for the upstream branch using git branch --set-upstream-to origin/NAME_OF_REMOTE_BRANCH (Refer the following link to know more [set allow upstream](http://stackoverflow.com/questions/6089294/why-do-i-need-to-do-set-upstream-all-the-time)

* step 6:Sync the remote with local using the following command  git pull origin master --allow-unrelated-histories(You would run into following issue where the "push is rejected" and "fatal: refusing to merge unrelated histories" refer the following to know more [allow unrelated histories](http://stackoverflow.com/questions/37937984/git-refusing-to-merge-unrelated-histories)

* step 7: Push your commits to the repo using git push origin NAME_OF_REMOTE_BRANCH