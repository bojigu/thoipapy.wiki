THOIPA runs standalone on Linux only, because it depends on external programs (freecontact, cd-hit, rate4site) that are not available on Windows or macOS.

## Quick start

### Route A: install from PyPI (simplest)

Create a fresh, empty environment. Every thoipapy dependency is pinned to an exact version, so it will not install cleanly alongside existing packages.

    conda create --name thoipapy python=3.13
    conda activate thoipapy
    pip install "thoipapy>=2.1"

Ask for 2.1 or newer: releases up to 1.2.0 (published 2018-2021) install without error but fail on the first prediction, because the model they ship is a scikit-learn 0.23 pickle that no current scikit-learn can load.

With this route the external tools must also be on your PATH. On Debian/Ubuntu:

    sudo apt-get install ncbi-blast+ cd-hit rate4site freecontact

### Route B: conda environment from the repository (fully reproducible)

This route also pins the python interpreter and the external command-line tools (blast, cd-hit, rate4site), and is how the test suite is run.

    git clone https://github.com/bojigu/thoipapy.git
    cd thoipapy
    conda env create -f environment.yml
    conda activate thoipapy
    pip install -e .

freecontact is not packaged for conda on any channel and is installed separately:

    sudo apt-get install freecontact        # with root
    ./scripts/install_freecontact.sh        # without root, into the active conda env (Debian/Ubuntu x86_64 only)

## Running a prediction

BLAST queries go to NCBI by default, and NCBI requires automated clients to identify themselves. Predictions raise an error if no contact address is set:

    export THOIPA_NCBI_CONTACT_EMAIL=your.name@example.com

Create one input file per protein as described in [[THOIPA input]] — a `.txt` file containing csv rows (name / TMD_seq / full_seq) — then:

    python -m thoipapy.predict -d /path/to/your/input     # runs every .txt file in the folder
    python -m thoipapy.predict -i /path/to/one/protein.txt    # runs a single file

Add `-f /path/to/output` to choose the output folder; by default an `output` folder is created next to the input folder. See [[Running example]] and [[Interpreting THOIPA output]].

## Optional: run BLAST against a local database

NCBI throttles automated clients, and queue waits of hours are possible. For repeated use, build a local BLAST database and point thoipapy at it:

    python scripts/build_local_blast_db.py
    export THOIPA_LOCAL_BLAST_DB=/mnt/shared/blastdb/uniref90

When `THOIPA_LOCAL_BLAST_DB` is set, blastp runs locally instead of querying NCBI, and no contact email is needed. Notes:

* the script builds UniRef90 by default: ~32 GB download, and around 160 GB of free disk in total (download, FASTA and built database are kept side by side)
* the output directory and the database to build are constants at the top of the script (`BLAST_DB_DIR`, `DATABASE_TO_BUILD`) — edit them there
* for quick tests, build the small Swiss-Prot database instead (~90 MB download, builds in seconds). It is too shallow for production use: conservation and coevolution features degrade with shallow alignments

## Details

* [[Dependencies]]
* [[Installing python]]
* [[Downloading THOIPApy]]
* [[Installing THOIPApy]]
* [[Installing FreeContact]]
* [[Running example]]
* [[Interpreting THOIPA output]]
