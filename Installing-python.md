THOIPApy requires python 3.12 or newer (it is tested on python 3.13) and runs on Linux only.

We recommend [Miniforge](https://github.com/conda-forge/miniforge), which provides `mamba`, to manage python environments:

* download and install Miniforge for Linux
* create a dedicated environment: `mamba create --name thoipapy python=3.13`
* activate it: `mamba activate thoipapy`

The dedicated, empty environment matters: thoipapy pins every dependency to an exact version and will not install cleanly alongside existing packages.
