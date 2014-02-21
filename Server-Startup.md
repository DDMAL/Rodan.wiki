Running Rodan
--------------

From $RODAN_HOME, make sure to activate the virtual environment:

    $> source rodan_env/bin/activate

Next, start the server:

    $> python manage.py runserver_plus

([`runserver_plus`](http://pythonhosted.org/django-extensions/runserver_plus.html) is installed via the Django-extensions module, and has several advantages over the "regular" Django `runserver` command.)

Next, start celery:

    $> python manage.py celery worker --loglevel=info -E

Open your browser and open `http://localhost:8000` to test your install.