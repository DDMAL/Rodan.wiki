TODO

#### Rodan workers

**1**. Mount NFS folder:
 
````
$> service rpcbind start
$> mount -t nfs -o proto=tcp,port=2049 $RESOURCE_FILE_SERVER_IP:/ $RESOURCE_FOLDER_MOUNT_POINT
````

Try if the mounted folder works fine.

**2**. (Re)start supervisor:

````
$> sudo service supervisor restart
````

Check `sudo supervisorctl` for Rodan status.

Now, Rodan worker should be available.
