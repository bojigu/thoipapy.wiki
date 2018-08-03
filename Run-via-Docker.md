### RECOMMENDED : follow steps in Docker "getting started"
https://docs.docker.com/get-started/

### Open appropriate command-line terminal

* in Linux
  * use a regular terminal. Docker commands usually require root access.
* in Win10 pro or Win10 enterprise or above
  * open a command line terminal with admin rights
    * type `cmd` or `powershell` in the windows search box
    * right-click and "Run as administrator"
* in other versions of Windows that use Docker-Toolbox
  * search for the Docker Quickstart Terminal program in the program list or using search bar
  * right-click and "Run as administrator"
  * the terminal looks like this:

![run docker1](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker1.png)  

### Navigate to the docker_thoipapy directory where thoipapy docker is, e.g:
* in Linux
  * `cd /Where/docker_thoipapy/folder/is`
* in Windows
  * `C: & cd C:\Users\yourusername\projects\thoipa\docker_thoipa`

### Download dependencies and build image
`docker build -t thoipa .`

Don't forget the period `.` in the above line. The download can take longer than 5 minutes, depending on your internet connection.
During this step, everything in the docker_thoipa folder (including your input proteins) will be transferred into the docker container.
![run docker2](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker2.png) 

### Run standalone THOIPA
run `docker run thoipa`

This runs docker on the files in the container, transferred during the `docker build -t thoipa .` step.

It is normal for the program to pause after "starting_download_homologues_from_NCBI." This typically takes 2-10 minutes for each protein, depending on the NCBI BLAST server.
![run docker3](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker3.png)  


The THOIPA prediction for each residue will be printed on the terminal:
![run docker4](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker4.png)  

See [[Interpreting THOIPA output]].

### Adjusting the input files
After changing the files in the "input" folder, run both 
`docker build -t thoipa .` and `docker run thoipa` commands again.

### Transfer output from Docker container to your computer
Get the Docker CONTAINER ID for thoipa:
`docker container ls --all`
![run docker5](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker5.png)  

Copy all output files to computer.

For example, if the CONTAINER ID is 1204803a81c8:

`docker cp 1204803a81c8:/app/output/ ./`

### Alternatively, copy the individual THOIPA output files to computer
`docker cp 1204803a81c8:/app/output/bnip3/THOIPA_out.xlsx ./output/THOIPA_out.xlsx`  
'bnip3' is the 'name' given in the 00_test_protein.txt in the input folder, users should give the proper name here.
