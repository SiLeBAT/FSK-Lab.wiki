# Implementation
* Project: `de.bund.bfr.knime.fsklab.nodes`
* Class: `de.bund.bfr.knime.fsklab.nodes.controller.LibRegistry`

# Description
`LibRegistry` is a singleton that handles the R libraries used by the models in FSK-Lab. Instead of leaving the installation of required libraries to the models, FSK-Lab makes use of `LibRegistry` to retrieve or install missing libraries.
The libraries are kept in a tiny local CRAN repository avoiding duplicates and unnecessary downloads of libraries already installed. This repository is build on top of Microsoft's R package [miniCRAN](https://cran.r-project.org/web/packages/miniCRAN/index.html).
