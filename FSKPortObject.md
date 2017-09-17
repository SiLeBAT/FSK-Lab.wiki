FSK-Lab introduces a custom [KNIME port object](https://www.knime.com/docs/api/index.html?org/knime/core/node/port/class-use/PortObject.PortObjectSerializer.html) to exchange models across its nodes.

# Implementation
* Project: `de.bund.bfr.knime.fsklab.nodes`
* Class: `de.bund.bfr.knime.fsklab.FskPortObject`

# Contents
The `FSKPortObject` contains:
* Model script (`String`)
* Parameters script (`String`)
* Visualization script (`String`)
* Model metadata encoded as a RAKIP Generic model.
* R workspace file with the results of running the model. It may be `null` if the model has not been run.
* List of library files. Files of the libraries used by the model.