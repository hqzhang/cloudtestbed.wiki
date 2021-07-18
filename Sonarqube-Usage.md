Sonarqube Usage
```
0. Sonar Configuration

1. Maven sonar

2. sonar-scanner

```
Nexus Installation
```
1. Install sonarqube 
```
project: myangular
Token:myangulartoken
4f16c9828e2b2aa50afe00922d0b3a8d9edca0af
sonar-scanner \
  -Dsonar.projectKey=myangular \
  -Dsonar.sources=. \
  -Dsonar.java.binaries=target/classes \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=4f16c9828e2b2aa50afe00922d0b3a8d9edca0af

1) in sonarqube, generate token

2) in Jenkins, install plugin of Qoarqube, credential

3) in Jenkins, create credential with secret text type for token

4) in Jenkins system config, add sonarqube config with url and token

5) in Jenkins tool configure, add sonar scanner.

6) create job

2. Config sonarqube
1) git clone https://github.com/gouthamchilakala/PetClinic.git

2) run /usr/local/opt/sonarqube/bin/sonar console
   Run /usr/local/opt/sonar-scanner/sonar-scanner/bin/sonar-scanner
 
3) create project with token cd2ff10b50b4055aa5d4988208e4dcdfa3c861e6

4) cd PetClinic and 
 mvn compile sonar:sonar \
  -Dsonar.projectName=projectname \
  -Dsonar.projectVersion=projectversion \
  -Dsonar.projectKey=mytest \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=cd2ff10b50b4055aa5d4988208e4dcdfa3c861e6

5)view scan result.

6) mvn sonar:sonar vs sonarscanner
   Man sonar is much deeper.
7) mvn clean deploy sonar:sonar

8) Jenkinsfile
node {
  stage('SCM') {
    git 'https://github.com/foo/bar.git'
  }
  stage('SonarQube analysis') {
    def scannerHome = tool 'SonarScanner 4.0';
    withSonarQubeEnv('My SonarQube Server') { // If you have configured more than one global server connection, you can specify its name
      sh "${scannerHome}/bin/sonar-scanner"
    }
  }
}
```