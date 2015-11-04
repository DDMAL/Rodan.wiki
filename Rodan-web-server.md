TODO

#### Prepare database

Activate virtual environment:

````
$> source rodan_env/bin/activate
````

Then synchronize database and create superuser. The `migrate` command will prompt for a PostgreSQL superuser access: select `1`, and enter `$DB_SU_USER` and `$DB_SU_PASSWORD`.

````
(rodan_env)$> python manage.py makemigrations
(rodan_env)$> python manage.py migrate
(rodan_env)$> python manage.py createsuperuser
````
