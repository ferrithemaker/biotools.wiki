**Description** :

This node reads and parses a unformated nucleotide or amino acid sequence.

**Input** :

* _msg.payload_ : An unformated string sequence.

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Input_ : Defines the type of data that would be parsed. **_[nucleotide / amino acid]_** 

* _Allow degenerate base symbols_ : Defines if the degenerate nucleotide base symbols defined by IUPAC/IUB will be parsed. **_[yes / no]_**

* _Id_ : Defines a custom _Id_ for the node (this parameter is not releated with _Name_ parameter). This Id is requiered if this node is used as an input for a node with two inputs.

**Outputs** :

* _msg.payload.id_ : the id defined at the _Id_ parameter.

* _msg.payload.sequence_ : String of parsed nucleotide sequence.

* _msg.payload.protein_ : String of parsed amino acid sequence.
