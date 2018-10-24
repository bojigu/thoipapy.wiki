### Installation
* follow the latest instructions to install Docker Community Edition for your operating system
   * https://docs.docker.com/install/
* Windows
   * https://docs.docker.com/docker-for-windows/install/
   * currently the installation differs between Win10 pro and above, and other windows versions.
* Linux Ubuntu
   * https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce
### Test
* open a terminal and input "docker"
* this command should print the docker help documentation, resembling the following

![new_docker_help](https://www.projectatomic.io/images/new_docker_help.png)

* if the output includes "docker is not recognised"
  * double-check the installation instructions
  * in Windows, a common problem is that the docker command is not recognised, even when installation is successful. This can be solved by [adding the folder containing docker.exe to the path environmental variables.](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho)
