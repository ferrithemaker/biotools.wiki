**Description** :

This node returns the nucleotide sequence type.

**Input** :

* _msg.payload.sequence_ : Original nucleotide sequence string.

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Allow degenerate base symbols_ : Defines if the degenerate nucleotide base symbols defined by IUPAC/IUB will be parsed. **_[yes / no]_**

**Outputs** :

* _msg.payload_ : The function returns the type of the nucleotide sequence **_[RNA / DNA / wrong sequence / undefined]_**
