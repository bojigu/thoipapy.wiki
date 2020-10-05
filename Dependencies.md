## THOIPA standalone predictor dependencies

### Operating system
* THOIPApy is platform independent. However due to external software (below), the standalone predictor currently only works on Linux
* In theory, THOIPApy should run on a Linux virtual machine and via Docker

### Python
 * we recommend [Anaconda python](https://www.anaconda.com/download/), which contains most standard scientific packages
    * see the eccpy Wiki for notes on [installation](https://github.com/teese/eccpy/wiki/Installing-python), [updating](https://github.com/teese/eccpy/wiki/Updating-python), and also on Windows, [setting up environmental variables](https://github.com/teese/eccpy/wiki/Win-environmental-variables).

### Python dependencies
* `conda create --name thoipapy` to create a virtual environment for thoipapy
* `conda activate thoipapy` to activate the virtual environment named "thoipapy"
* `conda install pip`
* `pip install thoipapy` should install the necessary python dependencies
* required scientific packages : numpy, scipy, scikit-learn, biopython, pandas, matplotlib, seaborn
* required packages of Mark Teese should also be installed : korbinian, pytoxr, weighslide

### External software dependencies
* freecontact
* phobius (which requires perl)
* CD-HIT
* rate4site