step.1<br>
`docker-compose run web rails new . --force --database=mysql --skip-bundle`
<br>
<br>
step.2<br>
config/database.ymlの編集<br>
```
default: &default
adapter: mysql2
encoding: utf8
pool: 5
username: root
password: root # docker-compose.ymlのMYSQL_ROOT_PASSWORD
host: db # docker-compose.ymlのサービス名
```