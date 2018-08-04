### Transfer output from Docker container to your computer
Get the Docker CONTAINER ID for thoipa:
`docker container ls --all`
![run docker5](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker5.png)  

* find "thoipa" under the IMAGE column
* find the CONTAINER ID associated with the thoipa image
* paste the following into a text file `docker cp 1204803a81c8:/app/output/ ./`
* select and copy your thoipa CONTAINER ID
* replace the example CONTAINER ID (1204803a81c8) with your own CONTAINER ID

Now using your own CONTAINER ID, run the command to copy output files to computer.

`docker cp 1204803a81c8:/app/output/ ./`

### See [[Interpreting THOIPA output]].


## Next step:

[[Remove docker containers]]