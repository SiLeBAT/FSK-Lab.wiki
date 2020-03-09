The R workspaces internally in FSK-Lab are to be replaced with HDF5 files. There are several cases:
1. Load or save workspace from port object (PO).
2. Load or save workspace from combined port object (CPO).
3. Set workspace as null. A null object pattern or Java8 Optional may be considered.
4. Create workspace in file system (runner).
5. Load workpace from FSKX in reader (similar to 1 and 2).
6. Copy workspace to FSKX in writer (similar to 1 and 2).

Each node is handling the workspaces in a different manner
| Node | Behaviour |
| - | - |
| Creator | Set workspace as null (no data yet) |
| Editor | Set workspace from first input port |
| Joiner | Set workspace as null (no data yet) |
| Simulator | Set workspace from input port |
| Reader | Extract workspace from FSKX to temporary file |
| Writer | Copy temporary workspace file to FSKX |
| Runner | Save workspace to temporary file |

## Implementation
The FskPortObject is loading and copying the workspace during serialization and deserialization. Since all the nodes related to the model have the same workspace, this may be copied and loaded multiple times. Instead it would be better to use a proxy object in the port object that only contains information on how to access the workspace. When the workspace of a model has already been loaded from a FSKX, the rest of nodes related to this model would not need to load the same file again into multiple temporary files but instead would just deserialize the proxy object from JSON.

A proxy object could be an interface:
> ![](img/hdf5_impl.png "HDF5 implementation")

WorkspaceManager gives access to the HDF workspace file and an optional R workspace that may be not present (Java 8 Optional). LocalWorkspaceManager is used for local workspaces in the filesystem such as the ones created after running the model. This are usually created in a temporary file and only the path to this file is needed. For FSKX files two extra location fields are needed to find the workspaces (R and HDF) inside of the FSKX archive with the [getEntryByLocation method of the CombineArchive toolkit](https://doc.bio.informatik.uni-rostock.de/CombineArchive/de/unirostock/sems/cbarchive/CombineArchive.html#getEntryByLocation-java.lang.String-).

## Mapping to HDF data types
The R models produce R workspace whose results need to be converted to HDF. A mapping is needed to convert R data to HDF.

| HDF | R | Python |
| - | - | - |
| String | Character | str |
| Integer | Integer | int |
| Float | Numeric | float |
| Array | Atomic vector | list |

- Booleans and complex numbers are not explicitly supported by HDF.
- Arrays can be have up to 32 dimensions (rank), thus there is no need to define matrix types. HDF arrays have a shape attribute that can be checked programatically.
- The supported types for arrays are the primitives in the table (*String*, *Integer* and *Float*). All the components in an array must be of the same type. In R, the atomic vectors coerce components to a common type like string. Unlike R, Python lists may contain different types of components but these are coerced when written into HDF.

### R examples
The following example creates datasets for primitives, arrays and matrixes using the R package hdf5r.

```R
library(hdf5r)
f <- H5File$new("mytestfile.hdf5", mode="w")

# Create scalar datasets
string_scalar <- f$create_dataset("string_scalar", "John Doe")
integer_scalar <- f$create_dataset("integer_scalar", 7)
float_scalar <- f$create_dataset("float_scalar", 3.14)
boolean_scalar <- f$create_dataset("boolean_scalar", FALSE)

# Create vector datasets
string_vector <- f$create_dataset("string_vector", c("Hola", "Adios"))
integer_vector <- f$create_dataset("integer_vector", sample(1:10, 5))
float_vector <- f$create_dataset("float_vector", runif(5, 1, 10))
boolean_vector <- f$create_dataset("boolean_vector", sample(c(TRUE, FALSE), 5, TRUE))

# Create matrix datasets
string_matrix <- f$create_dataset("string_matrix", matrix(sample(letters, 9), 3, 3))
integer_matrix <- f$create_dataset("integer_matrix",
                                   matrix(sample.int(15, size = 9, replace = TRUE), nrow = 3, ncol = 3))
float_matrix <- f$create_dataset("float_matrix",
                                 matrix(runif(9, 1, 10), nrow = 3, ncol = 3))
boolean_matrix <- f$create_dataset("boolean_matrix",
                                   matrix(sample(c(TRUE, FALSE), 9, TRUE), nrow = 3, ncol = 3))
```

### Python examples
The following example creates datasets for primitives, arrays and matrixes using the Python package h5py.

```Python
import h5py
import numpy as np

# Creating a file
with h5py.File('mytestfile.hdf5', 'w') as f:

    # Create scalar datasets
    string_scalar = f.create_dataset("string_scalar", data="John Doe")
    integer_scalar = f.create_dataset("integer_scalar", (), data=7, dtype="int")
    float_scalar = f.create_dataset("float_scalar", (), data=3.14, dtype="float")
    boolean_scalar = f.create_dataset("boolean_scalar", data=False)

    # Create vector datasets
    string_vector = f.create_dataset("string_vector", data=["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"])
    integer_vector = f.create_dataset("integer_vector", data=[0, 1, 2, 3, 4])
    float_vector = f.create_dataset("float_vector", data=[0.0, 1.1, 2.2, 3.3, 4.4])
    boolean_vector = f.create_dataset("boolean_vector", data=np.random.choice(a=[True, False], size=(5, )))

    # Create matrix datasets
    string_matrix = f.create_dataset("string_matrix", data=[["Lunes", "Martes"], ["Monday", "Tuesday"], ["Montag", "Dienstag"]])
    integer_matrix = f.create_dataset("integer_matrix", data=np.random.randint(0, 10, (3,3)))
    float_matrix = f.create_dataset("float_matrix", data=np.random.rand(3, 3))
    boolean_matrix = f.create_dataset("boolean_matrix", data=np.random.choice(a=[True, False], size=(3, 3)))
```