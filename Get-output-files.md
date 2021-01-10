### UPDATE: The following page is deprecated. We no longer recommend the older docker scripts available at https://github.com/bojigu/docker_thoipapy. Please contact us if you require a dockerised THOIPA server.

### Transfer output from Docker container to your computer

Use an [appropriate command](https://stackoverflow.com/questions/16840409/how-to-list-containers-in-docker) to list the previously created docker containers.

`docker ps -l`

![run docker6](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker6.png)  

* find the "CONTAINER_ID" associated with the "thoipa" image
* run the command to copy the files from the docker container to your computer

`docker cp YOUR_CONTAINER_ID:/app/output/ ./`

E.g.

`docker cp 30c9b3460d04:/app/output/ ./`

* An output directory should now be created, with the relevant output files.

![run docker7](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker7.png)  

### Next step:
[[Remove docker containers]]

### See also
[[Interpreting THOIPA output]]