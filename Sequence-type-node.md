Description:

Returns the nucleotide sequence type.

The traslation procedure will silenty ignore degenerate base symobols to avoid a multiple amino acid sequences output.

Input :

msg.payload.sequence : Original RNA nucleotide sequence string.
Parameters :

Name : Defines node custom name. Blank field means that the node has the default name.
Outputs :

_msg.payload.protein : Translated amino acid sequence string.