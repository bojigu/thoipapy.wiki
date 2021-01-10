### UPDATE: The following page is deprecated. We no longer recommend the older docker scripts available at https://github.com/bojigu/docker_thoipapy. Please contact us if you require a dockerised THOIPA server.

### delete downloaded docker components
* to free up space, delete old containers with the following command

`docker system prune`

NOTE: After running the prune command, building a new container with `docker build -t thoipa .` will take longer, as all dependencies need to be downloaded again.

### OPTIONAL: kill docker running processes
The THOIPA docker should exit automatically, and be listed as "exited(0)" in the list of containers. However, you can specifically kill the process as follows:

`docker kill YOUR_CONTAINER_ID`

### OPTIONAL: check that all containers are deleted
After running `docker system prune`, use an [appropriate command](https://stackoverflow.com/questions/16840409/how-to-list-containers-in-docker) to check that there are no more containers

`docker container ls -all`

OR

`docker ps -a`

If all previous container have been deleted, this should return an empty table header. 

![run docker8](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker8.png)  
