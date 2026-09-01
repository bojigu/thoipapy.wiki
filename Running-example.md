## Command-line method

* create your input files as described in [[THOIPA input]] — one `.txt` file per protein, containing csv rows (name / TMD_seq / full_seq)
* set the contact address that is sent with each NCBI BLAST query (required; predictions raise an error without it):

    export THOIPA_NCBI_CONTACT_EMAIL=your.name@example.com

* run all proteins in a folder:

    python -m thoipapy.predict -d /path/to/your/input

* or run a single protein:

    python -m thoipapy.predict -i /path/to/your/input/P02724.txt

* `-f /path/to/output` optionally sets the output folder; by default an `output` folder is created next to the input folder
* the BLAST step queries NCBI over the internet and can take from minutes to hours depending on NCBI's queue; see the local-database alternative in [[Standalone predictions on linux]]
* output for each protein is stored in a subfolder named by an md5 hash of its sequences. BLAST results found there are reused on re-runs; delete the protein's output subfolder to force a fresh BLAST search

## Direct python method
* see the notes under [[Direct python method]]

## Make your own method
* If you have suggested improvements, please fork the repository and make a pull request.
