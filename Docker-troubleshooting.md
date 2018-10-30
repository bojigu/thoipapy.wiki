### "docker not recognised as a command" in Windows
* check that the folder containing the docker.exe is in the path environmental variables
* for operating systems other than Win10 pro, use the "Docker Quickstart Terminal"

### cannot get list of docker containers
* the [appropriate command](https://stackoverflow.com/questions/16840409/how-to-list-containers-in-docker) to get the list of containers depends on the docker version
* Older versions of docker use:  
`docker ls -a`
* Newer versions of docker use:  
`docker container -ls`