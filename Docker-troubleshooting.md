### "docker not recognised as a command" in Windows
* check that the folder containing the docker.exe is in the path environmental variables
   * Find the .exe, usually located as C:\Program Files\Docker\Docker\resources\bin
   * follow the instructions online at [geekswithblogs.net](http://geekswithblogs.net/renso/archive/2009/10/21/how-to-set-the-windows-path-in-windows-7.aspx), [aaronstannard](http://www.aaronstannard.com/post/2012/08/17/How-to-Setup-a-Proper-Python-Environment-on-Windows.aspx), or elsewhere.
* for operating systems other than Win10 pro, use the "Docker Quickstart Terminal"

### cannot get list of docker containers
* the [appropriate command](https://stackoverflow.com/questions/16840409/how-to-list-containers-in-docker) to get the list of containers depends on the docker version
* Older versions of docker use:  
`docker ls -a`
* Newer versions of docker use:  
`docker container -ls`