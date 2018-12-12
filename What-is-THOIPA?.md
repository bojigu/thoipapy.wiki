THOIPA is a machine-learning algorithm for the prediction of transmembrane domain (TMD) homodimer interfaces.

## FAQ
#### What does THOIPA mean?
Transmembrane HOmodimer Interface Prediction Algorithm

#### Is there a THOIPA server?
Sorry, only THOIPA standalone is implemented.

The standalone program (using Docker) is platform-independent.

#### Where is the THOIPA citation?
 * publication is in progress

#### What is the THOIPA input?
* a protein name, the TMD sequence, and the full protein sequence

#### What is the THOIPA output?
* a probability for each residue that it is at a homotypic TMD interface

#### How accurate is THOIPA?
* the top 1-5 residues according to THOIPA are particularly useful
* in blind prediction, THOIPA performs well in comparison to other techniques, however
* *prediction of protein-protein interaction interfaces is always difficult*
* we recommend using THOIPA
  * to guide experiments (e.g. choosing which residues to mutate)
  * in combination with other molecular modelling approaches

#### Does THOIPA give a dimer structure?
* No. But THOIPA could provide "evolutionary restraints" for your own modelling approaches.
* THOIPA might help you pick the best structure from automated TMD dimer structure predictors such as [TMDOCK](http://www.membranome.org/tm_server.php)

#### How was THOIPA trained?
* the training dataset consists of interface residues from TMDs with well-characterised self-interaction
* THOIPA is a classifier. The training residues were labelled as either "interface" or "non-interface."

#### Why is the THOIPA prediction so AMAZINGLY ACCURATE for well-studied TMD dimers such as Glycophorin A?
* the THOIPA machine learning algorithm utilises a [training dataset](https://osf.io/rxqyw/) that included well-studied TMDs such as Glcophorin A and BNIP3.
* if your input protein is in the training dataset, the THOIPA result will match the available experimental data. This is not a true prediction. The result will also differ from the predictions in the associated THOIPA publication, which were obtained using "leave-one-out" validation methods.
* TIP: avoid using THOIPA for TMDs in the training dataset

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