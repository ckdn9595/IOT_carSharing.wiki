서버상에서 Docker컨테이너로 구동중이다


``docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=a104sqlserver -d -p 5050:3306 mysql``으로 컨테이너 생성하였음

```bash
# MySQL Docker 컨테이너 중지
$ docker stop mysql-container

# MySQL Docker 컨테이너 시작
$ docker start mysql-container

# MySQL Docker 컨테이너 재시작
$ docker restart mysql-container
```

## 외부 프로그램 이용 DB테이블 조회하기

MySQL Workspace나 DBeaver와 같은 외부 DB관리 프로그램 이용하여 접속.
|서버주소(포트 포함)|계정|비밀번호|
|----|----|----|
|i6a104.p.ssafy.io:5050|root|a104sqlserver|


>DB명 "sys"내부에 테이블 생성하였음
> - 테이블 생성 쿼리문은 erdcloud설계 기반으로 작성되었으며 develop에 merge되어있음. 차후 변경사항 있을 시 해당 쿼리문을 변경하여 사용.