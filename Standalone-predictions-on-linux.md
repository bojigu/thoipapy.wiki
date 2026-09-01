THOIPA runs standalone on Linux only, because it depends on external programs (freecontact, cd-hit, rate4site) that are not available on Windows or macOS.

## Quick start

### Route A: install from PyPI (simplest)

Create a fresh, empty environment. Every thoipapy dependency is pinned to an exact version, so it will not install cleanly alongside existing packages.

```bash
mamba create --name thoipapy python=3.13
mamba activate thoipapy
pip install "thoipapy>=3.0"
```

Ask for 3.0 or newer. Releases up to 1.2.0 install without error and then fail on the first prediction, because the model they ship is a scikit-learn 0.23 pickle that no current scikit-learn can load. 2.0.0 and 2.1.0 run, but they pass the protein name to a shell and they score the wrong sequence with rate4site whenever that name contains a hyphen.

With this route the external tools must also be on your PATH. On Debian/Ubuntu:

```bash
sudo apt-get install ncbi-blast+ cd-hit rate4site freecontact
```

### Route B: conda environment from the repository (fully reproducible)

This route also pins the python interpreter and the external command-line tools (blast, cd-hit, rate4site), and is how the test suite is run.

```bash
git clone https://github.com/bojigu/thoipapy.git
cd thoipapy
mamba env create -f environment.yml
mamba activate thoipapy
pip install -e .
```

freecontact is not packaged for conda on any channel and is installed separately, either with root:

```bash
sudo apt-get install freecontact
```

or without root, into the active environment (Debian/Ubuntu x86_64 only):

```bash
./scripts/install_freecontact.sh
```

## Build a local BLAST database

**Do this before running predictions.** THOIPA searches NCBI over the network only as a fallback. NCBI throttles automated clients and queues can run to hours, which is too slow for routine use and unusable for a webserver or a test suite. A local search returns in seconds and gives deeper alignments.

```bash
python scripts/build_local_blast_db.py
export THOIPA_LOCAL_BLAST_DB=/mnt/shared/blastdb/uniref90
```

`BLAST_DB_DIR` and `DATABASE_TO_BUILD` are constants at the top of the script; edit them there to choose the location and which database to build.

**Start small, then scale up.** Build a small database first and confirm a prediction runs end to end, before committing hours of download and disk to the production database:

| database | download | notes |
| --- | --- | --- |
| Swiss-Prot | ~90 MB | builds in seconds; use it to prove the pipeline works. Too shallow for real predictions: conservation and coevolution features degrade badly with shallow alignments |
| UniRef50 | ~9 GB | a realistic intermediate for testing at close to production scale |
| UniRef90 | ~32 GB | the production database. Allow around 160 GB of free disk: the download, the expanded FASTA and the built database are all kept side by side |

The script ships entries for Swiss-Prot and UniRef90. UniRef50 follows the same URL pattern, `https://ftp.uniprot.org/pub/databases/uniprot/uniref/uniref50/uniref50.fasta.gz`, and can be added to the `DATABASES` dict in the same shape as the others.

## Running a prediction

Create one input file per protein as described in [[THOIPA input]] — a `.txt` file containing csv rows (name / TMD_seq / full_seq) — then run every file in a folder:

```bash
python -m thoipapy.predict -d /path/to/your/input
```

or a single file:

```bash
python -m thoipapy.predict -i /path/to/one/protein.txt
```

Add `-f /path/to/output` to choose the output folder; by default an `output` folder is created next to the input folder. See [[Running example]] and [[Interpreting THOIPA output]].

If `THOIPA_LOCAL_BLAST_DB` is not set, the BLAST step goes to NCBI instead. NCBI requires automated clients to identify themselves, so that path also needs a contact address, and predictions raise an error without one:

```bash
export THOIPA_NCBI_CONTACT_EMAIL=your.name@example.com
```

## Details

* [[Dependencies]]
* [[Installing python]]
* [[Downloading THOIPApy]]
* [[Installing THOIPApy]]
* [[Installing FreeContact]]
* [[Running example]]
* [[Interpreting THOIPA output]]
