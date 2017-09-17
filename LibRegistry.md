# Implementation
* Project: `de.bund.bfr.knime.fsklab.nodes`
* Class: `de.bund.bfr.knime.fsklab.nodes.controller.LibRegistry`

# Description
`LibRegistry` is a singleton that handles the R libraries used by the models in FSK-Lab. Instead of leaving the installation of required libraries to the models, FSK-Lab makes use of `LibRegistry` to retrieve or install missing libraries.

The libraries are kept in a tiny local CRAN repository avoiding duplicates and unnecessary downloads of libraries already installed. This repository is build on top of Microsoft's R package [miniCRAN](https://www.r-pkg.org/pkg/miniCRAN).

The CRAN repository is created in a temporary folder which is deleted after JVM shutdown.

# Contents
## Repository path
Path where the binary and source libraries are downloaded. It constitutes a CRAN mirror. This path is used to access the files of the libraries needed by the model. An use case is the Writer node which includes all the necessary library files in the FSK file.

## Installation path
Path where the libraries are installed to. This path is used for the models to use their required libraries.

## Set of installed libraries
Set of strings with the names of the installed libraries. It is a convenience set; faster than issuing an R command to query the underlying CRAN repository.

## Repository type
String indicating the package type.

| OS      | Repository type |
| ------- | --------------- |
| Windows | win.binary      |
| Mac     | mac.binary      |
| UNIX    | source          |

# RWrapper
`RWrapper` is an utility class within `RController` that eases up issuing R commands by wrapping the most used commands in Java methods. Since the R commands are issued with pieces of strings, the smallest typo could break a node execution.

| Function | Origin | Description |
| :------- | :----: | :---------- |
| `library` | R | Loads an R library. |
| `installPackages` | R | Installs a local R package. |
| `addPackage` | miniCRAN | Add a list of packages to a miniCRAN repository. |
| `checkVersions` | miniCRAN | Get file paths for the specified packages. |
| `makeRepo` | miniCRAN | Creates a local repository in the specified path. |
| `pkgDep` | miniCRAN | Retrieve package dependencies. |