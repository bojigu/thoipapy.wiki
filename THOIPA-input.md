THOIPA needs a protein name, the TMD sequence, and the full protein sequence.

Package that into one input file per protein, named `your_protein_name.txt`, holding three comma-separated rows. The file can be written in any text editor, or saved from excel as "CSV (comma delimited)".

### The input format

`your_protein_name.txt`

```
name,your_protein_name_here
TMD_seq,YOUR_TMD_SEQUENCE_HERE
full_seq,YOUR_FULL_PROTEIN_SEQUENCE_HERE
```

### An example

`1c17_A.txt`

```
name,1c17_A
TMD_seq,AAVMMGLAAIGAAIGIGILG
full_seq,MENLNMDLLYMAAAVMMGLAAIGAAIGIGILGGKFLEGAARQPDLIPLLRTQFFIVMGLVDAIPMIAVGLGLYVMFAVA
```

Notes:

* the file extension must be `.txt`; `python -m thoipapy.predict -d` only picks up `.txt` files
* protein names should not contain commas
* to run a batch, put one such file per protein in a single folder (`1c17_A.txt`, `Q12983.txt`, `P02724.txt`, and so on) and pass that folder with `-d`

### The next step

See [[Running example]] and [[Interpreting THOIPA output]]. If you would rather call THOIPA from python, see [[Direct python method]].
