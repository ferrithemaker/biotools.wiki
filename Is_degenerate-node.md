**Description**:

This node checks of the original sequence of nucleotides contains degenerate base symbols. 

**Input**:

* _msg.payload.sequence_ : Original nucleotide sequence.


**Parameters**:

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

**Outputs**:

This node has two outputs:

* _First output_ : if sequence contanins degenerate base symbols, the original input _msg.payload.sequence_ is redirected to the first output.
* _Second output_ : if sequence **not** contanins degenerate base symbols, the original input _msg.payload.sequence_ is redirected to the second output.
