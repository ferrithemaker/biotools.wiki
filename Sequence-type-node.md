**Description** :

Returns the nucleotide sequence type.

**Input** :

msg.payload.sequence : Original nucleotide sequence string.

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Allow degenerate base symbols_ : Defines if the degenerate nucleotide base symbols defined by IUPAC/IUB will be parsed. **_[yes / no]_**

**Outputs** :

* _msg.payload_ : The function returns the type of the nucleotide sequence **_[RNA / DNA / wrong sequence / undefined]_**

* _msg.payload.protein_ : String of parsed amino acid sequence.

Name : Defines node custom name. Blank field means that the node has the default name.
Outputs :

_msg.payload.protein : Translated amino acid sequence string.