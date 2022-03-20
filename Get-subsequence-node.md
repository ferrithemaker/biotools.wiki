**Description** :

Returns a partial subsequence of the original input nucleotide sequence.

**Input** :

* _msg.payload.sequence_ : Original DNA / RNA nucleotide sequence string.

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _From_ : The initial position of the subsequence. The first position of the sequence is not the 0 index position but 1 to comply with the GenBank file format.

* _To_ : The final position of the subsequece. The final position of the sequence is also included on the output subsequence to comply with the gGenBank file format.

**Outputs** :

* _msg.payload.sequence_ : Parsed subsequence of DNA / RNA nucleotide string.

