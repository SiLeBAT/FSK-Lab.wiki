# Implementation
* Project: `de.bund.bfr.knime.fsklab.nodes
* Class: `de.bund.bfr.knime.fsklab.nodes.controller.IRController`

# Contents

| Method | Description |
| :----- | :---------- |
| `initialize` | Initialize everything which may fail. This includes starting up servers/checking for libraries, etc. |
| `isInitialized` | |
| `setUseNodeContext` | Set whether to user `NodeContext` for Threads. |
| `isUsingNodeContext` | |
| `getREngine` | |
| `eval(String, boolean)` | Evaluate R code. This may have side effects on the workspace of the RController. |
| `monitoredEval(String, ExecutionMonitor, boolean)` | Evaluate R code in a separate thread to be able to cancel it. |
| `assign(String, String)` | Assign an REXP an R variable. |
| `assign(String, REXP)` | Assign an REXP an R variable. |
| `monitoredAssign(String, REXP, ExecutionMonitor)` | Assigns an R variable in a separate thread to be able to cancel it. |
| `clearWorkspace(ExecutionMonitor)` | Clear the R workspace (remove all variables and imported packages) |
| `clearAndReadWorkspace(File, ExecutionMonitor)` |
| `exportFlowVariables(Collection<FlowVariable>, String, ExecutionMonitor)` | Write R variables into an R variable in the current workspace |
| `importFlowVariables(String)` | Get flow variables from a R variable. |
| `monitoredAssign(String, BufferedDataTable, ExecutionMonitor, int, String, boolean)` | |
| `importBufferedDataTable(String, boolean, ExecutionContext)` | |
| `importListOfLibrariesAndDelete()` | Get list of libraries imported in the current session and then delete those imports. |
| `saveWorkspace(File, ExecutionMonitor)` | Save the workspace in the current R session to the specified file. |
| `importDataFromPorts(PortObject[], ExecutionMonitor, int, String, boolean)` | Import RInputPorts and BufferedDataTables into the current R workspace. |