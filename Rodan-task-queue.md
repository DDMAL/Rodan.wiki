Rodan task queue provides a backend for distributing tasks to Rodan workers (that use Celery). We choose [RabbitMQ](http://www.rabbitmq.com/) for this purpose.


1. Download the latest version from the [RabbitMQ Website](https://www.rabbitmq.com/download.html) and install it. You can check to make sure it's running with this command:
````
$> sudo rabbitmq-server
````

2. After installing RabbitMQ, we need to set up a RabbitMQ "account" for Rodan. The "account" consists of three variables: `$USERNAME`, `$PASSWORD`, `$VHOST`.

````
$> sudo rabbitmqctl add_user $USERNAME $PASSWORD
$> sudo rabbitmqctl add_vhost $VHOST
$> sudo rabbitmqctl set_permissions -p $VHOST $USERNAME ".*" ".*" ".*"
````
3. Start the app with: 

````
$> sudo rabbitmqctl start_app
````



RabbitMQ provides the service for AMQP protocol, which is accessible through:

````
amqp://$USER:$PASSWORD@$HOST:$PORT/$VHOST
````

The default `$HOST` is `localhost`, and `$PORT` is `5672`.