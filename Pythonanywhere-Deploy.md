# pythonanywhere deploy (Flask)
* create venv
  ```bash
  mkvirtualenv --python=/usr/bin/python3.6 <env-name>
  workon <env-name>
  pip install -r requirements.txt
  ```
* create manual web app
* create db (mysql)
* set ut8 charset
  ```SQL
  ALTER DATABASE <db-name> CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
  ```
* create `.env` file from `.env_example`
* run migrations
  ```bash
  workon <env-name>
  flask db upgrade
  python first_deploy.py
  ```
* fix DB
  ```SQL
  ALTER TABLE users MODIFY tg_id BIGINT NOT NULL;
  ```
* setup WSGI
  ```Python
  # imports
  ...
  import os
  import time

  os.environ["TZ"] = "Europe/Moscow"
  time.tzset()
  
  # sys stuff
  ...

  from spbu4u_flask.py import app as application
  ```
* navigate to `<host>/tg/reset_webhook`
* success
