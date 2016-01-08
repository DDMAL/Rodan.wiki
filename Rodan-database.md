Rodan only supports [PostgreSQL](http://www.postgresql.org/) as its database backend at this moment. Please let us know through [GitHub issues](https://github.com/DDMAL/Rodan/issues) if you need the support of a different database backend.

After installing PostgreSQL, start it, log in database console as the PostgreSQL root user (typically on Ubuntu, run `sudo -u postgres psql` as root), and execute:

````
postgres=# create user $DB_USER with password '$DB_PASSWORD';
postgres=# alter user $DB_USER with createdb;  # add create db privilege for Django testing
postgres=# create database $DB_NAME;
postgres=# grant all privileges on database "$DB_NAME" to $DB_USER;
````

Replace `$DB_NAME`, `$DB_USER`, and `$DB_PASSWORD` above. Please notice necessary quotes (`'`, `"`).

After setting up the user and database, we need to allow PostgreSQL being accessed from the subnets of Rodan server and Rodan workers. First, add (or change) the following line to `/etc/postgresql/9.3/main/postgresql.conf`:

````
listen_addresses = '*'
````

Then, open `/etc/postgresql/9.3/main/pg_hba.conf`, and add following line for **each** of the subnets:

````
host  $DB_NAME  $DB_USER  $SUBNET  md5
````

Restart PostgreSQL.

#### Websocket messaging support

(Currently, Rodan has not provided any option for disabling Websocket messaging, although it is an extra functionality for Rodan. If you need an option for disabling it, please let us know through GitHub issues.)

**1**. Install [Redis](http://redis.io/), as the backend for Websocket messaging.

**2**. Install Python 2.7 and its extension for PostgreSQL (on Ubuntu, `apt-get install postgresql-plpython`).

**3**. Install Python package `redis` globally (`sudo pip install redis`).

**4**. Log in database console as Postgres root user. Create another PostgreSQL superuser account for registering Rodan bindings later from the Rodan server:

````
postgres=# create user $DB_SU_USER with password '$DB_SU_PASSWORD';
postgres=# alter user $DB_SU_USER with superuser;
````

**5**. Allow logging in with the newly created superuser from the subnets of Rodan server and workers. Open `/etc/postgresql/9.3/main/pg_hba.conf`, and add following line:

````
host  $DB_NAME  $DB_SU_USER  $RODAN_SERVER_IP/32 md5
````

**6**. Restart PostgreSQL.
