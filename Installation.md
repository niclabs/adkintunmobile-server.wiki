Dependency installation
-----------------------

Clone project:

```
$ git clone git@git.niclabs.cl:adkmobile/server.git
```

Install pip, VirtualEnv, postgres and others:

```
$ sudo apt-get install python3-dev
$ sudo apt-get install python-pip
$ pip install virtualenv
$ sudo apt-get install postgresql
```

Create and activate virtual enviroment:

```
$ virtualenv -p [python 3 interpreter] venv  
$ . venv/bin/activate
```

Install requirements (in the virtual enviroment):

```
$ pip install -r requirements.txt
```

Database configuration
----------------------
In postgres:

```
$ sudo -u postgres psql
# CREATE ROLE <USER> WITH PASSWORD '<SECRET-KEY>';
# ALTER ROLE <USER> WITH LOGIN SUPERUSER;
# CREATE DATABASE adkintun WITH OWNER <USER>;
```

If you also wish to run the tests:

```
# CREATE ROLE user_test WITH PASSWORD 'password_test';
# ALTER ROLE user_test WITH LOGIN SUPERUSER;
# CREATE DATABASE adkintun_test WITH OWNER user_test;
```

Then initiate and migrate the database:

```
$ python manage.py db init
$ python manage.py db migrate
$ python manage.py db upgrade
```

At last, populate the database with Carrier Data, and an Admin User

```
$ python manage.py populate
```
