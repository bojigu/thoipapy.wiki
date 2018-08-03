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
![run docker2](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker2.png) 

### Run standalone THOIPA
`docker run thoipa`

![run docker3](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker3.png)  
The THOIPA prediction for each residue will be printed on the terminal:
![run docker4](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker4.png)  

See [[Interpreting THOIPA output]].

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