**Description**: 

This node reads and parses a nucleotide JASPAR PFM (Position Frequency Matrix) file. (https://jaspar.genereg.net/docs/#raw-pfm-format)

**Input**:

* _msg.payload_ : string from text file with compatible JASPAR PFM format (https://jaspar.genereg.net/docs/#raw-pfm-format)

**Parameters**:

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Id_ : Defines a custom _Id_ for the node (this parameter is not releated with _Name_ parameter). This Id is requiered if this node is used as an input for a node with two inputs.

**Outputs**:

The output Node-RED msg.payload property includes an object with 3 properties:

* _msg.payload.id_ : the id defined at the _Id_ parameter.

* _msg.payload.information_ : the information header from the JASPAR PFM file.

* _msg.payload.PFMArray_ : the PFM array from the JASPAR PFM file.
