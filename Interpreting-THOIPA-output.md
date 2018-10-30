Example output folder:  
![run docker9](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/run_docker9.png) 

THOIPA outputs include:

**THOIPA_out.xlsx :** THOIPA predictions in excel format  
**THOIPA_out.csv :** THOIPA predictions in human-readable tab format (data separated by whitespace)  
**input.csv :** original input sequence  
**heatmap.png :** Heatmap of conservation, polarity, coevolution, and THOIPA prediction for each residue.  

THOIPA prediction csv and excel files include the following :  
  
![output2](https://github.com/bojigu/thoipapy/blob/master/thoipapy/docs/output2.png)  
  
 * residue_number: the residue position in the TMD
 * residue_name: the residue type
 * THOIPA: THOIPA prediction score. Interface residues have higher scores.


For further details on THOIPA output, see the FAQ in [[What is THOIPA?]].