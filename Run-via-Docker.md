### UPDATE: The following page is deprecated. We no longer recommend the older docker scripts available at https://github.com/bojigu/docker_thoipapy. Please contact us if you require a dockerised THOIPA server.

### RECOMMENDED : follow steps in Docker "getting started"
https://docs.docker.com/get-started/

### Open an appropriate terminal

* in Linux
  * use a regular terminal. Docker commands usually require root access.
* in Windows
  * in Win10 pro or Win10 enterprise or above
    * type `cmd` or `powershell` in the windows search box
    * right-click and "Run as administrator"
  * in other versions of Windows that use Docker-Toolbox
    * type `docker` in the windows search box
    * choose "Docker Quickstart Terminal"
    * right-click and "Run as administrator"
    * ![run docker1](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker1.png)  

### Navigate to the docker_thoipapy directory
* in Linux
  * `cd /path/to/your/docker_thoipapy`
* in Windows
  * `C: & cd C:\Users\yourusername\projects\thoipa\docker_thoipa`

### Download dependencies and build image
`docker build -t thoipa .`

Note the period `.` in the above line.  
The image download can take longer than 5 minutes.
The contents of the docker_thoipa directory (including your input proteins) will be transferred into the docker container.
![run docker2](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker2.png) 

### Run standalone THOIPA
`docker run thoipa`

It is normal for the program to pause after "starting_download_homologues_from_NCBI." Downloading takes 2-10 minutes per protein, depending on the NCBI servers.

Progress is logged to the console. When finished, the THOIPA prediction for each protein is also shown.

![run docker3b](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker3b.png)  

### Re-running for different input files
Change the files in the "input" folder as desired, delete the output folder, then re-run :  
`docker build -t thoipa .`  
`docker run thoipa`

### Next step
[[Get output files]]