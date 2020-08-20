**NOTE**: `{ }` denotes recommended version, `[ ]` denotes strict version. If version not specified, assume latest

## System Details

* OS - Ubuntu { 19.10 }

## Install (`sudo apt-get install`)

* git { 2.20 }
* python [ 2.7 ]
* python3 [ 3.7 ]
* python-pip { 18.1 }
* virtualenv { 15.1 }
* mysql-server mysql-client { 8.0 }
* nginx { 1.14 }
* libmysqlclient-dev (for django mysql adapter)
* libjpeg-dev (for pillow jpeg support)
* python-dev (for building various pip packages like pillow, pycrypto)
* imagemagick (for Pillow’s image.show() method to work)
* redis-server { 5 }

## Database Initialization

1. Follow [this](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04) guide to setup mysql root account
2. Open mysql shell with root account 
```
mysql -u root -p
```
3. Create new database for openshiksha
```
mysql> CREATE DATABASE openshiksha;
```
4. Create new user that openshiksha app can use to access mysql 
```
mysql> CREATE USER 'openshiksha_app'@'localhost' IDENTIFIED BY 'Soc1alsev@';
```
5. Grant all privileges to the new user on the new database
```
mysql> GRANT ALL PRIVILEGES ON openshiksha.* TO 'openshiksha_app'@'localhost';
```
6. Grant all privileges on test database to the new user
```
mysql> GRANT ALL PRIVILEGES ON test_openshiksha.* TO 'openshiksha_app'@'localhost';
```

## Code Checkout (`git clone`)

* [Openshiksha](https://github.com/openshiksha/openshiksha)
* [Openshiksha Cabinet](https://github.com/openshiksha/openshiksha-cabinet)

## Python Runtime Setup

1. `pip install virtualenvwrapper`
2. Append the following to your `~/.bashrc` or `~/.bash_profile`
```
export WORKON_HOME=$HOME/.virtualenvs
source ~/.local/bin/virtualenvwrapper.sh
``` 
3. Reload shell session
4. `mkvirtualenv openshiksha`
5. `workon openshiksha`
6. Navigate to root directory of local openshiksha repository
7. `pip install -r pip-requirements.txt`

## Proxy Cabinet using Nginx

1. Delete the contents of `/etc/nginx/nginx.conf` and put the following single line in it:
``` 
include <path-to-your-local-openshiksha-cabinet-repository>/devops/nginx.compiled.conf;
```
2. Navigate to root directory of local openshiksha-cabinet repository
2. `scripts/run.sh`

## Run Application

1. `scripts/collab/update.sh`
2. Start Celery worker and beat processes in separate shells

```
celery -A openshiksha worker -l info
celery -A openshiksha beat -l info -S django
```

3. `python manage.py runserver`


## Standard Accounts

The openshiksha application is initialized with the following standard accounts. The password for each account is `socialseva`.

1. `root` - superuser, use this to access the django admin
2. `openshiksha_admin_school_1` - school admin for the openshiksha school
