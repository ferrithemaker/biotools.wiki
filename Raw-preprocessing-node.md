**Description** :

This node reads and _eo_ parses a unformated nucleotide or amino acid sequence.
_e_
**Input** :

__msg.payload__: An unformated string sequence.

**Parameters**:

__input__: Defines the type of data that would be parsed. **__[nucleotide / amino acid]__** 

__allow degenerate base symbols__: Defines if the degenerate nucleotide base symbols defined by IUPAC/IUB will be parsed [yes / no]

**Outputs**:

__msg.payload.sequence__: String of parsed nucleotide sequence.

__msg.payload.protein__: String of parsed amino acid sequence.
