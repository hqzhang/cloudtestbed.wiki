# Access github and bitbucket can use git/curl/api/ etc.

##Get file content
```
curl https://raw.githubusercontent.com/hqzhang/cloudtestbed/master/ansible/hello.yml
curl https://bitbucket.org/wave-cloud/groovytest/raw/master/vars/Utils.groovy
mast can be commit id.
```
##Get file List
```
def out="curl https://api.bitbucket.org/2.0/repositories/${repos}/src/\${branch}/${folder}".execute().text
def out="curl https://bitbucket.org/rest/api-name/api-version/files/path/to/resource?"
```
##Get branch List
```
branch="git ls-remote https://hqzhang@bitbucket.org/hqzhang/solution-repo.git -b ${brch}".execute().text.substring(0,40)
    
```
##Get branch Commitid
```
```
