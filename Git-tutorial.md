---------------------
Git checkout branch
---------------------
`$ git checkout -b branch_name origin/branch_name`

---------------------
Git branch refresh
---------------------
```
$ git branch -a
or
$ git branch -r
$ git remote update origin --prune
```

---------------------
Git delete branch
---------------------
local:

`$ git branch -D BRANCH_NAME`

origin:

`$ git push origin --delete BRANCH_NAME`

---------------------
Git reorder commit with rebase 
---------------------
```
example :
$ git rebase -i HEAD~3
edit commit by message, usualy order by old time
```

---------------------
Git cherry-pick from another branch 
---------------------
```
$ git checkout master
$ git cherry-pick 62ecb3
```

---------------------
Git delete commit on remote
---------------------
`$ git push -f origin HEAD^:master`

---------------------
Git merge with squash 
---------------------
```
menggabungkan semua commit di branch tanpa commit:
$ git checkout master
$ git pull --rebase
$ git checkout namabranch
$ git rebase master
$ git checkout master
$ git merge --squash namabranch
menggabungkan semua commit di branch dengan commit:
$ git merge namabranch
```

---------------------
Git mirror 
---------------------
`git clone --bare https://source.gitrepository/repo.git destination_folder`

`git push --mirror https://newrepo/repo.git`
