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






Yunsol-ui-MacBook-Pro:~ yunsol$ docker images
REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
mysql/mysql-server   latest              a02eab9e2434        6 days ago          276MB
mongo                latest              05b3651ee24e        11 days ago         382MB
Yunsol-ui-MacBook-Pro:~ yunsol$ docker ps -a
CONTAINER ID        IMAGE                COMMAND                  CREATED             STATUS                   PORTS                 NAMES
7e345da8235c        mysql/mysql-server   "/entrypoint.sh mysq…"   6 minutes ago       Up 6 minutes (healthy)   3306/tcp, 33060/tcp   mysql
90278c7afd93        mongo                "docker-entrypoint.s…"   About an hour ago   Up About an hour         27017/tcp             mongo
Yunsol-ui-MacBook-Pro:~ yunsol$ 
