THOIPA is a machine-learning algorithm for the prediction of transmembrane domain (TMD) homodimer interfaces

## FAQ
#### What does THOIPA mean?
* Transmembrane HOmodimer Interface Prediction Algorithm

#### Is there a THOIPA server?
* yes, [www.thoipa.org](http://www.thoipa.org/)
* the THOIPA API and webserver is fully dockerised and can also be run locally. Please contact us as required.

#### What is the THOIPA citation?
 * [Yao Xiao, Bo Zeng, Nicola Berner, Dmitrij Frishman, Dieter Langosch, and Mark George Teese (2020) Experimental determination and data-driven prediction of homotypic transmembrane domain interfaces, Computational and Structural Biotechnology Journal](https://doi.org/10.1016/j.csbj.2020.09.035)

#### What is the THOIPA input?
* a protein name, the TMD sequence, and the full protein sequence

#### What is the THOIPA output?
* a probability for each residue that it is at a homotypic TMD interface

#### How accurate is THOIPA?
* the top 1-5 residues according to THOIPA are particularly useful
* in blind prediction, THOIPA performs well in comparison to other techniques, however *prediction of protein-protein interaction interfaces is still an immense challenge*
* we recommend using THOIPA
  * to guide experiments (e.g. choosing which residues to mutate)
  * in combination with other molecular modelling approaches

#### Does THOIPA give a dimer structure?
* No. But THOIPA could provide "evolutionary restraints" for your own modelling approaches.
* THOIPA might help you pick the best structure from automated TMD dimer structure predictors such as [TMDOCK](http://www.membranome.org/tm_server.php)

#### How was THOIPA trained?
* the training dataset consists of interface residues from TMDs with well-characterised self-interaction
* THOIPA is a classifier. The training residues were labelled as either "interface" or "non-interface."

#### Can THOIPA be applied to any TMD?
* yes, the vast majority of TMDs can be tested. 
* because single-pass membrane proteins evolve quickly, THOIPA does not require a minimum number of homologues. This approach differs from most predictors of residue contacts in multi-pass membrane proteins, where homologues are typically plentiful
* The webserver has implemented some minor restrictions.
  * TMD length must be between 13-30 residues
  * full protein length must be between 40-5000 residues
* we do not recommend using THOIPA for proteins in the 40-protein [training dataset](https://osf.io/rxqyw/) that included well-studied TMDs such as Glcophorin A. Any THOIPA prediction for these 40 proteins may include some machine "remembering" rather than machine learning. However, since the model relies on only a small number of features, the THOIPA results still differ substantially from the original experimental data. See the [full article](https://doi.org/10.1016/j.csbj.2020.09.035) for details.

#### Can THOIPA predict hot spots (protein-protein interaction sites) between polytopic proteins?
* usually not
* most protein-protein interactiong involves non-self, heterotypic helix contacts (e.g. TM1 contacting TM3)
* THOIPA would only be useful if you are sure that there is homotypic interaction (e.g. TM1 contacting TM1 in a parallel orientation)

#### Can THOIPA predict residues driving polytopic membrane protein folding?
* no 
* THOIPA only predicts homotypic TMD interfaces. 
* folding of polytopic (multi-pass) proteins involves heterotypic helix contacts

#### Can THOIPA predict if my TMD forms a dimer?
* no. THOIPA assumes that any input sequence is an experimentally confirmed dimer

#### Can THOIPA predict interfaces for TMD trimers and higher oligomers?
* yes. However most of the training dataset is assumed to be at least "dimer-like." 