FSK-Lab introduces a custom KNIME port object to exchange models across its nodes. The FSKPortObject contains:
* Model script (String)
* Parameters script (String)
* Visualization script (String)
* Model metadata encoded as a RAKIP Generic model.
* R workspace file with the results of running the model. It may be null if the model has not been run.
* List of library files. Files of the libraries used by the model.