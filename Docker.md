## Container

### 1. Portainer

Docker container를 Web UI를 통해 관리하는 툴.  
SSH 터미널에서 복잡한 명령어 입력할 필요없이, GUI로 제어 가능.  
Portainer를 사용하기 싫으면 터미널 CLI로 제어해도 무방.  
[https://i6a104.p.ssafy.io:9443](https://i6a104.p.ssafy.io:9443)로 접속.

|계정|비밀번호|
|----|----|
|a104|a104portainer|

### 2. Jenkins Controller

CI/CD  툴.  
[http://i6a104.p.ssafy.io:8080](http://i6a104.p.ssafy.io:8080)로 접속.

Gitlab `develop`브랜치에 변경사항이 생기면, Webhook을 통해 Jenkins Controller에 이를 알린다.  
Jenkins Controller는 Jenkins Agent에게 `develop`브랜치의 `Jenkinsfile`에 명시된 파이프라인에 따라 작업을 하도록 할당한다.

|계정|비밀번호|
|----|----|
|a104|a104jenkins|

### 3. Jenkins Agent

Jenkins Controller에서 Jenkins Agent에게 작업을 할당.  
`Jenkinsfile`에 명시된 파이프라인에 따라 작업을 수행.