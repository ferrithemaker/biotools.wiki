**Description** :

This node counts the number of nucleotides of the sequence **_[Adenine / Cytosine / Guanine / Thymine / Uracil / All]_** (degenerated or not degenerated).

**Input** :

* _msg.payload.sequence_ : Original nucleotide sequence string.

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Allow degenerate base symbols_ : Defines if the degenerate nucleotide base symbols defined by IUPAC/IUB will be parsed. **_[yes / no]_**

* _Data type_ : Defines de requested nucleotide information **_[Adenine / Cytosine / Guanine / Thymine / Uracil / All]_**

**Outputs** :

* _msg.payload_ : The function returns the number of the requested nucleotides of the sequence.