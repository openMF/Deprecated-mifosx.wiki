# Git common tasks

## Create a local branch

`create branch [new branch name]`

## Push local branch up to remote repository

`git push origin [branch name]`

## Delete remote branch

`git branch -D [branch name]`

## Delete remote branch

`git push origin :[branch name]`  OR
`git push origin --delete [branch name]`

## Prune local repository of all 'delete branches'

`git remote prune origin`

## List tags

`git tag`

## Create a tag

`git tag -a mifos-il-beta-? -m "Mifos Individual Lending: version beta-?"`

## Push tags to remote repository

`git push --tags`