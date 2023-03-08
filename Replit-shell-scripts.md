
`.gitMergeRepos.sh`

```
#!/bin/sh
# To run the commands:
# sh .gitMergeRepos.sh

git config --global user.email "EMAIL"
git config --global user.name "USER_NAME"

# Push changes to Git
git push origin NAME_OF_BRANCH # NAME_OF_BRANCH

# Commit changes to git
git commit -a -m 'Merged conversion to classes, keeping the previous class to support any projects that need it.'

# Push changes to Git
git push origin NAME_OF_BRANCH # NAME_OF_BRANCH

#optional: 
git checkout main
git merge NAME_OF_BRANCH # NAME_OF_BRANCH
git checkout NAME_OF_BRANCH # NAME_OF_BRANCH

# Navigate back to project root
```