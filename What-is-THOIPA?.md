THOIPA is a machine-learning algorithm for the prediction of transmembrane domain (TMD) homodimer interfaces.

## FAQ
#### Where is the THOIPA citation?
 * publication is in progress

#### What is the THOIPA input?
* a protein name, the TMD sequence, and the full protein sequence

#### What is the THOIPA output?
* a probability that residue is at a homotypic TMD interface

#### How accurate is THOIPA?
* the top 1-5 residues according to THOIPA are particularly useful
* in blind prediction, THOIPA performs well in comparison to other techniques, however
* *prediction of protein-protein interaction interfaces is always difficult*
* we recommend using THOIPA to guide experiments, or in combination with other molecular modelling approaches

#### How was THOIPA trained?
* the training dataset consists of interface residues from TMDs with well-characterised self-interaction
* THOIPA is a classifier. The training residues were labelled as either "interface" or "non-interface."

#### Why is the THOIPA prediction so AWESOMELY ACCURATE for Glycophorin A and BNIP3?
* these TMDs were in the training dataset
* the machine-learning algorithm is simply "remembering" the experimental data
* see the associated publication for the full list of proteins used for training
* we recommend testing THOIPA on TMDs where the interface is proposed but not certain

#### Can THOIPA predict hot spots (protein-protein interaction sites) between polytopic proteins?
* usually not
* most protein-protein interactiong involves non-self, heterotypic helix contacts (e.g. TM1 contacting TM3)
* if you are sure that there is homotypic interaction

#### Does THOIPA help me predict membrane protein folding?
* No. 
* THOIPA only predicts homotypic TMD interfaces. 
* Folding of polytopic (multi-pass) proteins involves heterotypic helix contacts

#### Can THOIPA predict if my TMD forms a dimer?
* No. THOIPA assumes that any input sequence is an experimentally confirmed dimer

#### Can THOIPA predict interfaces for TMD trimers and higher oligomers?
* Yes. However most of the training dataset is assumed to be at least "dimer-like." 