Rodan task queue provides a backend for distributing tasks to Rodan workers (that use Celery). We choose [RabbitMQ](http://www.rabbitmq.com/) for this purpose.

After installing RabbitMQ, we need to set up a RabbitMQ "account" for Rodan. The "account" consists of three variables: `$USERNAME`, `$PASSWORD`, `$VHOST`.

````
$> sudo rabbitmqctl add_user $USERNAME $PASSWORD
$> sudo rabbitmqctl add_vhost $VHOST
$> sudo rabbitmqctl set_permissions -p $VHOST $USERNAME ".*" ".*" ".*"
````

RabbitMQ provides the service for AMQP protocol, which is accessible through:

````
amqp://$USER:$PASSWORD@$HOST:$PORT/$VHOST
````

The default `$HOST` is `localhost`, and `$PORT` is `5672`.