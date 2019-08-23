### Docker Container for MySQL DB


$ docker run --name mysql 
  -e MYSQL_USER=rob -e MYSQL_PASSWORD=123456 -e MYSQL_DATABASE=bookshelf 
  -p 3306:3306 -d mysql/mysql-server:5.7