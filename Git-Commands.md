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