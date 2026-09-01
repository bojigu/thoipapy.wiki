## THOIPA standalone predictor dependencies

### Operating system
* Linux only. The pipeline calls external programs (freecontact, cd-hit, rate4site) that are not available on Windows or macOS.

### Python
* python 3.12 or newer (tested on python 3.13), see [[Installing python]]
* every python dependency is pinned to an exact version, deliberately: THOIPA is scientific software whose output must stay reproducible, and a version range resolves to something different on every install
* because of the exact pins, install thoipapy into a fresh, empty environment

### Python packages
* installed automatically by `pip install "thoipapy>=3.0"`
* main scientific stack: numpy, scipy, scikit-learn, biopython, pandas, matplotlib, seaborn (exact versions in [pyproject.toml](https://github.com/bojigu/thoipapy/blob/develop/pyproject.toml))

### External software
* blast, cd-hit and rate4site
  * installed by the repository's [environment.yml](https://github.com/bojigu/thoipapy/blob/develop/environment.yml) (the reproducible route), or
  * on Debian/Ubuntu: `sudo apt-get install ncbi-blast+ cd-hit rate4site`
* freecontact — not packaged for conda on any channel, see [[Installing FreeContact]]
* phobius and perl are **no longer required**: the n_TMDs feature was dropped in thoipapy 2.0.0 and the model was retrained without it ([details](https://github.com/bojigu/thoipapy/blob/develop/docs/n_TMDs_dropped.md))

### BLAST database
* a local BLAST database is strongly recommended, see [[Standalone predictions on linux]]
* without one, homologues are fetched from NCBI over the network, which is slow enough to be impractical for anything but a one-off prediction
