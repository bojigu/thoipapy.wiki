Each protein's output folder contains:

**THOIPA_out.xlsx :** THOIPA predictions in excel format  
**THOIPA_out.csv :** THOIPA predictions in human-readable format (data separated by whitespace)  
**heatmap.png / heatmap.pdf :** heatmap of conservation, polarity, coevolution, and THOIPA prediction for each residue  
**input.csv :** copy of the original input sequences  
**logfile.txt :** log of the prediction run  
**datafiles/ :** intermediate files, including the cached BLAST results and the full feature table (THOIPA_full_out.csv)

THOIPA prediction csv and excel files include the following :

![output2](https://github.com/bojigu/thoipapy/blob/develop/thoipapy/docs/output2.png)

 * residue number: the residue position in the TMD
 * residue name: the residue type
 * THOIPA: THOIPA prediction score. Interface residues have higher scores.

For further details on THOIPA output, see the FAQ in [[What is THOIPA?]].
