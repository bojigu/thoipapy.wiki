## Installed with pip

Check the install:

    python -c "import thoipapy; print(thoipapy.__file__)"

A `ModuleNotFoundError` here usually means pip installed into a different python than the one on your PATH. Activate the environment you installed into, or call pip as `python -m pip`.

## Installing from source

If you cloned the repository from GitHub, install from the repository root into a fresh environment:

    conda env create -f environment.yml
    conda activate thoipapy
    pip install -e .

This is the fully reproducible route: environment.yml also pins the python interpreter and the external command-line tools (blast, cd-hit, rate4site).
