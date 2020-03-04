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

## TODO: Mapping to HDF data types
The R models produce R workspace whose results need to be converted to HDF. A mapping is needed to convert R data to HDF.