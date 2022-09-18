# local docker deploy (polling)
* install docker
* create `.env` file from `.env_example`
* to build and run
  ```bash
  docker-compose up --build -d
  ```
* to stop  
  ```bash
  docker-compose down
  ```

# local deploy (polling)
* mysql
  * if docker:
    ```bash
    # init mysql
    docker run --name=mysqldb --env="MYSQL_ROOT_PASSWORD=<root_password>" -p 3306:3306 -d mysql:latest
    # connect as root
    docker exec -it mysqldb mysql -u root -p <root_password>
    ```
  * Setup DB
  ```SQL
  CREATE DATABASE spbu4u;
  ALTER DATABASE spbu4u CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
  CREATE USER 'spbu4u'@'%' IDENTIFIED BY '<password>';
  GRANT ALL PRIVILEGES ON spbu4u.* to 'spbu4u'@'%';
  ```
* create `.env` file from `.env_example`
* create and activate virtualenv for Python 3.6
* run migrations
  ```bash
  flask db upgrade
  python first_deploy.py
  ```
* start bot polling
  ```bash
  python spbu4u_tg.py
  ```
