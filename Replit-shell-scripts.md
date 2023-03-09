
`.gitMergeRepos.sh`

```
#!/bin/sh
# Repo: ReplitDBFunctions

# To run the commands:
# sh .gitMergeRepos.sh

# Many "$VARIABLE" are secrets stored in Replit projects. 

git config --global user.email $github_email
git config --global user.name $github_username

# Push changes to Git
git push
git push origin $github_ReplitDBFunctions_working_branch # NAME_OF_BRANCH

# Commit changes to git
git commit -a -m # User will be prompted for a MESSAGE

# Push changes to Git
git push origin $github_ReplitDBFunctions_working_branch # NAME_OF_BRANCH

#optional: 
git checkout main
git push
git merge $github_ReplitDBFunctions_working_branch # NAME_OF_BRANCH
git checkout $github_ReplitDBFunctions_working_branch # NAME_OF_BRANCH

# Navigate back to project root
```