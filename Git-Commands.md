1. create repo in github

2. download repo from github
   git clone http://github.com/hqzhang/cloudtestbed

3. save the change on local
   git add newfile
   git commit -m "add new file"

4. upload change into repo
   git push origin  local:remote
   git push origin  local (local=remote)

5. update local repo
   git fetch origin 
   git merge origin/localbr
   git pull origin remote

6. view change and branch
   git branch   (local)
   git branch  -r (remote)
   git status   (after change/commit)
   git log      (after commit)

7. git other commands