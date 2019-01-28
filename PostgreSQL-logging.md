By default only exceptions are logged by the database. You can set it up to log every request or just modification requests.

1.Enter Postgres container
`cd 7cart/docker/`
`sudo docker ps`

`CONTAINER ID        IMAGE                   
2aa75adce8dd        bitnami/nginx:latest 
dcdb7be8910d        docker_phpfpm
fada3f0c1ff2        bitnami/postgresql:9.6
26b4cec173a3        bitnami/node:8`

`sudo docker exec -it <CONTAINER ID of your bitnami/postgresql container> /bin/bash`

2. Add logging setting to PostgreSQL config file:

To log  INSERT, UPDATE and DELETE requests
`echo "log_statement = 'mod'" > /opt/bitnami/postgresql/conf/postgresql.conf`

To log all requests
`echo "log_statement = 'all'" > /opt/bitnami/postgresql/conf/postgresql.conf`

3.Reload configuration files
` pg_ctl reload -D /opt/bitnami/postgresql/data/`


