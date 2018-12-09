## Troubleshooting

Problem #1: `EACCES: permission denied, mkdir '/bitnami/mariadb'`

The solution was found [here](https://github.com/bitnami/bitnami-docker-mariadb/issues/136#issuecomment-354644226) and worked in an Arch-linux system:

1. Open `7cart/docker-compose.yml` file 
2. Insert `fix-postgres-permissions` block like this:
```
version: '2'

services:
........
  fix-postgres-permissions:
    image: 'bitnami/postgresql:9.6'
    user: root
    command: chown -R 1001:1001 /bitnami
    volumes:
    - ./data/postgres:/bitnami
    ........
``` 
 2. Add `depends_on` clause inside `postgresql` block like this:
``` 
  postgresql:
  .....
      depends_on:
      - fix-postgres-permissions
      ```
