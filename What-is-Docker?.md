* With Docker you can run a small, minimal version of linux on any operating system. 
* This means you can run the THOIPApy predictor on Windows. For linux, it saves you a lot of installation steps and prevents compatibility problems.
* what do I have to do?
  * install Docker on your machine
  * download a Docker script that we have prepared
  * copy your input files into the appropriate folder
  * type in a simple run command
* And then you can have a relaxing cup of tea while Docker
  * downloads and implements a minimal instance of linux
  * downloads and implements instances of perl and python (and whatever else thoipa needs)
  * downloads and installs thoipapy
  * runs the THOIPA predictor on all your input files
  * [in progress] transfers your datafiles from the Docker "container" back to your file system
  * [in progress] closes and deletes the running Docker containers
  * puts your empty teacup in the dishwasher