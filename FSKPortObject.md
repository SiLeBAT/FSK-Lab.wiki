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

# Serializer
`FskPortObject` implements its own [PortObjectSpecSerializer](https://www.knime.com/docs/api/org/knime/core/node/port/PortObject.PortObjectSerializer.html) that loads and saves the contents of each `FskPortObject` in a workflow.

`Serializer` deals with the following ZipEntries.

| Order | Name | Is mandatory | Description |
| :---: | :--- | :----------: | :---------- |
| 1 | model.R | Mandatory | Model script |
| 2 | param.R | Mandatory | Parameters script |
| 3 | viz.R | Mandatory | Visualization script |
| 4 | metaData | Optional | RAKIP generic model |
| 5 | workspace | Optional | Workspace file |
| 6 | library.list | Optional | Libraries names |

The `Serializer#loadPortObject` method also installs, through [LibRegistry](https://github.com/SiLeBAT/FSK-Lab/wiki/LibRegistry), all the needed R libraries by the current FSK model. This way, the R libraries are obtained when the workflow is opened.

The metadata from the RAKIP Generic model is described at https://github.com/SiLeBAT/FSK-Lab/wiki/Metadata.
