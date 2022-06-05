# Git advanced command
```
git fetch          # just get remote change info

git pull.          # git fetch plus git merge

git merge mybranch  # merge mybranch to master at master and a new dummy commit is added

git branch mybranch # create new branch == git checkout -b mybranch

git checkout mybranch    # switch branch

git add -u .             # add modified files to stage add and NEVER use git add . command

git commit -a  -m msg    # save change to local repo

git stash.               # temp save current enviromet and git stash pop when come back
git stash pop            # when you are back to branch

git rebase master        # at branch cool-feature
git merge cool-feature.  # at master merge and no dummy commit is added

git sqash. 
git checkout main && git pull && 
git checkout mybranch && git rebase -i main &&
git push force-with-least

git checkerrypick commit-id # like patch to pick which commit will merge to current space.


```
#Git Credential Settings

```
0. user/pass settings
i) client side:

1. ssh git settings
i) client side: 
ssh-keygen -t rsa 
into ~/.ssh/id_rsa,id_rsa.pub
ii) server side:
copy id_rsa.pub into server into ~/.ssh/authorized_keys
for github, add id_rsa.pub into https://github.com/settings/keys


``` 

1. Trigger Jenkins Job by git
```
1. vim post-push
.githooks
post-push
#!/bin/bash
set -x
job=$(basename `pwd`)
job=alphatest3
user=hongqi
token=1133079f045e85425d214a8ac75e58c804
url="localhost:8080"
echo "Trigger a build"
curl -I -X POST http://${user}:${token}@${url}/job/${job}/buildWithParameters
2. export PATH='pwd':$PATH
3. alias gpush(){ git add $1 && git commit -m update && git push && post-push'
4. gpush somefile
```
1. create repo in github
```
   login https://github.com/hqzhang
```
2. download repo from github
```
   git clone http://github.com/hqzhang/cloudtestbed
```
3. save the change on local
```
   cd cloudtestbed
   touch newfile (create new file or change a existing file)
   git add newfile            (add the file into stage)
   git commit -m "add new file" (save the change with log)
```
4. upload change into repo
```
   git push origin localbr:remotebr (save change to remote and create a branch remotebr if unavailable)
   git push origin  localbr (localbr=remotebr)
```
5. update local repo
```
   git fetch origin ( just download)
   git merge origin/localbr( merge download with localbr)
   git pull origin remotebr (download and merge remotebr to local)
```
6. view change and branch
```
   git branch   (display local br)
   git branch  -r (display remote br)
   git status   (after change/commit)
   git log      (after commit)
```
7. git other commands
```
   git reset --hard HEAD~2 (clean recently 2 change log)
   git commit --amend      (save the change and use same log)
```