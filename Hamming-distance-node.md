
**Description**:

This node calculates the hamming distance between two not degenerated nucleotide sequences of the same size.

**Inputs** :

This node requieres two different input nodes. Each input node requieres a diferent _Id_ parameter.

Each input node requieres a data string of not degenerated nucletodide sequence at _msg.payload.sequence_ 

* _msg.payload.sequence_ : Original nucleotide sequence string. 

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

**Outputs** :

* _msg.payload_ : The hamming distance value. 