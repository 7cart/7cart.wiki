By default only exceptions are logged by the database. You can set it up to log every request or just modification requests.

1.Enter Postgres container
`cd 7cart/docker/`
`sudo docker ps`
`CONTAINER ID        IMAGE                    COMMAND                  CREATED             STATUS              PORTS                                                      NAMES`
`2aa75adce8dd        bitnami/nginx:latest     "/entrypoint.sh /run…"   3 days ago          Up 3 days           0.0.0.0:8000->8000/tcp, 8080/tcp                           docker_nginx_1_d1a325c7009b`
`dcdb7be8910d        docker_phpfpm            "docker-php-entrypoi…"   3 days ago          Up 3 days           0.0.0.0:9000->9000/tcp                                     docker_phpfpm_1_f428ef09ae3a`
`fada3f0c1ff2        bitnami/postgresql:9.6   "/app-entrypoint.sh …"   3 days ago          Up 3 days           0.0.0.0:5438->5432/tcp                                     docker_postgresql_1_ce2fec29c13b`
`26b4cec173a3        bitnami/node:8           "sh -c 'npm install …"   5 weeks ago         Up 3 days           0.0.0.0:4200->4200/tcp, 3000/tcp, 0.0.0.0:7020->7020/tcp   docker_nodejs_1_1cd6429385e6`

`sudo docker exec -it <CONTAINER ID of your bitnami/postgresql container> /bin/bash`

2. Add logging setting to PostgreSQL config file:

To log  INSERT, UPDATE and DELETE requests
`echo "log_statement = 'mod'" > /opt/bitnami/postgresql/conf/postgresql.conf`

To log all requests
`echo "log_statement = 'all'" > /opt/bitnami/postgresql/conf/postgresql.conf`

3.Reload configuration files
` pg_ctl reload -D /opt/bitnami/postgresql/data/`


