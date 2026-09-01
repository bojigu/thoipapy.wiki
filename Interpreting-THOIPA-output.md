Each protein's output folder contains:

**THOIPA_out.csv :** THOIPA predictions in CSV format  
**THOIPA_out.xlsx :** the same predictions in excel format  
**heatmap.png / heatmap.pdf :** heatmap of conservation, polarity, coevolution, and THOIPA prediction for each residue  
**input.csv :** copy of the original input sequences  
**logfile.txt :** log of the prediction run  
**datafiles/ :** intermediate files, including the cached BLAST results and the full feature table (THOIPA_full_out.csv)

The prediction files contain:

 * residue number: the residue position within the TMD
 * residue name: the residue type
 * residue number in full sequence: the same residue numbered within the submitted protein, for use against the real sequence
 * THOIPA: THOIPA prediction score. Interface residues have higher scores.

For further details on THOIPA output, see the FAQ in [[What is THOIPA?]].
