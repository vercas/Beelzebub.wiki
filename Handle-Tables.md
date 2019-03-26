IPC endpoints in Beelzebub are represented via _handles_.  
A handle is an integer that makes sense only in the context of a handle table.  
Each handle table will contain two types of handles: local and remote.  
Local handles only make sense to the owner of the handle table, and remote handles point to local handles *in another handle table*.  

### Handle domain

A **handle domain** represents a set of handle tables and _active_ hazard handles that allows messaging between handles in the handle tables.  
In the predictable future, the system will only have one handle domain. This should change at some point.  

### Hazard Handles

In order to help keep the handle tables efficient, memory safety needs to be ensured in order to mitigate the ABA problem when performing atomic operations.  
For this, **hazard handles** are used. A hazard handle consists of a hazard pointer to a handle entry within a handle table.  

