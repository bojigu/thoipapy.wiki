* THOIPA needs the following
  * a protein name
  * the TMD sequence
  * the full protein sequence
* If you think programming could be fun, try [[Direct python method]]
* The easiest way to run THOIPA is to package the above information into a csv input file entitled "your_protein_name.txt"
   * CSV = comma-separated-values
   * can be created in excel (File, save-as, choose format : "CSV (comma delimited) *.csv")
   * can be pasted into an empty text file

### The input csv format: 

your_protein_name.txt

    name,your_protein_name_here
    TMD_seq,YOUR_TMD_SEQUENCE_HERE
    full_seq,YOUR_FULL_PROTEIN_SEQUENCE_HERE

### An example:

1c17_A.txt

    name,1c17_A
    TMD_seq,AAVMMGLAAIGAAIGIGILG
    full_seq,MENLNMDLLYMAAAVMMGLAAIGAAIGIGILGGKFLEGAARQPDLIPLLRTQFFIVMGLVDAIPMIAVGLGLYVMFAVA

* protein names should not contain commas

### Create a folder containing the input files for all proteins of interest :
e.g.

1c17_A.txt

Q12983.txt

P02724.txt

and so on..

### The next step:
see [[Interpreting THOIPA output]]