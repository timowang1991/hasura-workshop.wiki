# Docker for Mac

* install [docker for mac](https://docs.docker.com/docker-for-mac/install/)

* verify with your command line
```shell
$ docker -v
Docker version 19.03.12, build 48a66213fe   # newer is fine 

$ docker-compose -v
docker-compose version 1.26.2, build eefe0d31   # newer is fine
```

<br /><br />

# Hasura
* git clone this repo
```shell
git clone https://github.com/timowang1991/hasura-workshop.git
```

* run hasura
```shell
cd hasura-workshop/

docker-compose up
```

* verify by opening your browser with http://localhost:8080
![image](https://user-images.githubusercontent.com/5511042/98459340-f1e48200-21d4-11eb-8622-eeee331e9d7d.png)

<br/><br/>

# Handler Server
```shell
cd hasura-workshop/handlers

docker-compose up
```

* verify by checking the message
```
handler-server_1  | > handlers@1.0.0 dev /app
handler-server_1  | > nodemon server
handler-server_1  | 
handler-server_1  | [nodemon] 2.0.6
handler-server_1  | [nodemon] to restart at any time, enter `rs`
handler-server_1  | [nodemon] watching path(s): *.*
handler-server_1  | [nodemon] watching extensions: js,mjs,json
handler-server_1  | [nodemon] starting `node server.js`
handler-server_1  |
handler-server_1  | handler server ready on 3000
```