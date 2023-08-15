Currently Rodan jobs are divided into 3 groups: Base jobs, Python3 jobs, and GPU jobs. You can see more detailed information of required ports and author at the source files or by opening the jobs in Rodan.

## Base jobs
#### [Resource Distributor](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/resource_distributor.py#L8)  
Specifies the eligible resource types for input.

#### [Labeler](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/labeler.py#L8)  
Add label to resources.

## Python3 jobs


#### [Hello World Jobs](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/helloworld/helloworld.py)  
Including Hello World, Hello World Multiple Ports and Hello World - Python3 jobs. These jobs sole functions are to test basic Rodan functionalities such as job queues, input/output ports, etc.

### [PIL-Rodan jobs](https://github.com/DDMAL/Rodan/tree/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/pil_rodan) 
Wrappers for PIL tasks in Rodan.

> #### [Red Filtering](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/pil_rodan/red_filtering.py)  
> Filters a spectrum of red color from image

> #### [Resize Image](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/pil_rodan/resize.py)  
> Resize an image.

> #### [PNG (RGB)](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/pil_rodan/resize.py)   
> Convert image to png format

> #### [TIFF](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/pil_rodan/to_tiff.py)  
> Convert image to tiff format



### [Gamera-4 Jobs](https://github.com/DDMAL/Rodan/tree/c578706fed0cc7e062306d14db1513f569033de5/rodan-main/code/rodan/jobs/gamera_rodan)  




## GPU jobs
(currently not compatible with Apple Silicon chips for local deployment. See more [here](https://github.com/DDMAL/Rodan/wiki/Running-Rodan-on-ARM))
