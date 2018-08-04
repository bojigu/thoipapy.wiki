## delete containers
* after docker implementation of THOIPA finishes, the images are still saved on your hard-drive
* to free up space, delete containers with the following command

`docker system prune`

After running the prune command, building a new container with `docker build -t thoipa .` will take longer, as all dependencies need to be downloaded again.

## optional
### check that there are no more containers

`docker container ls -all`

After running `docker run thoipa`, this shows the containers. If you've run the "prune" command, this should return the header (CONTAINER ID, IMAGE, etc) to an empty table with no actual CONTAINER IDs

### closing docker processes
Currently the thoipa docker should exit automatically [listed as exited(0) in the container table], so there should be no need to actually kill the running container using the following line

`docker kill YOUR_CONTAINER_ID`