**Description** :

This node reads and parses a unformated nucleotide or amino acid sequence.

**Input** :

* _msg.payload_ : An unformated string sequence.

**Parameters** :

* _input_ : Defines the type of data that would be parsed. **_[nucleotide / amino acid]_** 

* _allow degenerate base symbols_ : Defines if the degenerate nucleotide base symbols defined by IUPAC/IUB will be parsed. **_[yes / no]_**

**Outputs** :

* _msg.payload.sequence_ : String of parsed nucleotide sequence.

* _msg.payload.protein_ : String of parsed amino acid sequence.
