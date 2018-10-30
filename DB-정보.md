아래의 DB설치는 Mac OS X, Docker에서 진행함

mongo DB 계정 생성

> use admin
switched to db admin
> db.createUser({user:'yunsol', pwd:'yunsol123', roles:['root']})
Successfully added user: { "user" : "yunsol", "roles" : [ "root" ] }
> 



MySQL 설치
bash-3.2$ docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=password mysql/mysql-server

bash-3.2$ docker exec -it mysql bash
bash-4.2# mysql -uroot -ppassword