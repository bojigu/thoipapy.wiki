### Transfer output from Docker container to your computer
Get the Docker CONTAINER ID for thoipa:
`docker container ls --all`
![run docker5](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker5.png)  

Copy all output files to computer.

For example, if the CONTAINER ID is 1204803a81c8:

`docker cp 1204803a81c8:/app/output/ ./`

Next step:

[[Remove Docker containers]]