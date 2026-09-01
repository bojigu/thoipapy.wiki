## Command-line method

Create your input files as described in [[THOIPA input]] — one `.txt` file per protein, containing csv rows (name / TMD_seq / full_seq).

Point THOIPA at your local BLAST database (strongly recommended, see [[Standalone predictions on linux]]):

```bash
export THOIPA_LOCAL_BLAST_DB=/mnt/shared/blastdb/uniref90
```

Run every protein in a folder:

```bash
python -m thoipapy.predict -d /path/to/your/input
```

Or run a single protein:

```bash
python -m thoipapy.predict -i /path/to/your/input/P02724.txt
```

Notes:

* `-f /path/to/output` optionally sets the output folder; by default an `output` folder is created next to the input folder
* output for each protein is stored in a subfolder named by an md5 hash of its sequences. BLAST results found there are reused on re-runs; delete the protein's output subfolder to force a fresh BLAST search

Without `THOIPA_LOCAL_BLAST_DB`, homologues are fetched from NCBI over the network. That path additionally requires a contact address, and can queue for hours:

```bash
export THOIPA_NCBI_CONTACT_EMAIL=your.name@example.com
```

## Direct python method

See the notes under [[Direct python method]].

## Make your own method

If you have suggested improvements, please fork the repository and make a pull request.
