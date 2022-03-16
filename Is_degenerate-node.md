**Description**:

This node checks of the original sequence of nucleotides contains degenerate base symbols. 

**Input**:

The original sequence is expected on msg.payload.sequence.

**Outputs**:

2 outputs:

- First output: if sequence contanins degenerate base symbols, the msg.payload.sequence is redirected to the first output.
- Second output: if sequence not contanins degenerate base symbols, the msg.payload.sequence is redirected to the second output.

**Parameters**: