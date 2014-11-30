Generate an ERD from the code (ugly but quick):

````shell
python manage.py graph_models rodan > rodan_erd.dot
dot -Tpng rodan_erd.dot > rodan_erd.png
````

-----------

Old Rodan ERD:
![Rodan ERD](https://f.cloud.github.com/assets/163183/445940/c3c581fa-b1c8-11e2-89a6-a5999492a63a.jpg)