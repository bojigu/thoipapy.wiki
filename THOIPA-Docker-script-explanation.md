# Our Docker setup
In the docker_thoipapy folder, there are three main files named:
 * dockerfile ,a text document that contains all the commands a user could call on the command line to assemble an image, the dockerfile mainly install perl, python, freecontact, thoipapy, thoipapy dependencies in the docker environment.
 * app.py, the standalone thoipapy prediction application python script.
 * requirements.txt, the python dependencies for thoipapy.  

# Our Docker script
### Install Perl Image
 * FROM perl:5.20

### Install Python Image
 * FROM python:3.6-slim

### Install necessary dependencies
 * RUN apt-get update && apt-get install -y --no-install-recommends tk-dev && rm -r /var/lib/apt/lists/*
 * RUN apt-get update \
    && apt-get --yes --no-install-recommends install \
        python3 python3-dev \
        python3-pip python3-venv python3-wheel python3-setuptools \
        build-essential \
        graphviz git \
    && rm -rf /var/lib/apt/lists/*

### Install freecontact
 * RUN apt-get update && apt-get install -y --no-install-recommends freecontact && rm -r /var/lib/apt/lists/*

### Setup working directory
Set the working directory to /app

`WORKDIR /app`

Copy the current directory contents into the container at /app

`ADD . /app`

### Install python dependencies for thoipapy
 * RUN pip install -r requirements.txt

### Install thoipapy module using pip
 * RUN pip install thoipapy

### Run the thoipapy standalone application
 * CMD python -W ignore app.py -i input.txt -f ./
