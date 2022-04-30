**Description**:

This node returns de amino acid translation of the original RNAm sequence.

The traslation procedure will silenty ignore degenerate base symobols to avoid a multiple amino acid sequences output.

**Input** :

* _msg.payload.sequence_ : Original RNA nucleotide sequence string.

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

**Outputs** :

* _msg.payload.protein_ : Translated amino acid sequence string.

