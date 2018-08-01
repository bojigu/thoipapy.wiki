## THOIPA standalone predictor dependencies

### Operating system
* THOIPApy is platform independent. However due to external software (below), the standalone predictor currently only works on Linux
* In theory, THOIPApy should run on a Linux virtual machine and via Docker

### Python dependencies
* a number of python dependencies should be automatically installed via pip. These include numpy, scipy, scikit-learn, biopython, pandas, matplotlib, seaborn, and some small packages by Mark Teese (korbinian, pytoxr, weighslide)

### External software dependencies
* freecontact
* phobius (which requires perl)