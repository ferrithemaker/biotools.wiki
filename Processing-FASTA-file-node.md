**Description**: 

This node reads and parses a FASTA format file.

**Input**:

* _msg.payload_ : string from text file with compatible FASTA format (https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp)

The nucletodie and amino acid symobls are defined by IUB/IUPAC.

**Parameters**:

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Input_ : Type of data from FASTA file. _**[nucleotide / protein]**_

* _Seq. number_ : In case of multiFASTA file, the number of the FASTA data structure to be parsed. _(default: 1)_ 

* _Id_ : Defines a custom _Id_ for the node (this parameter is not releated with _Name_ parameter). This Id is requiered if this node is used as an input for a node with two inputs.

**Outputs**:

The output Node-RED msg.payload property includes an object with 4 properties:

* _msg.payload.id_ : the id defined at the _Id_ parameter.

* _msg.payload.sequence_ : this string type property can include a nucleotide sequence (ACTGUNKSYMWRBDHV-) in uppercase.

* _msg.payload.protein_ : this string type property can include an amino acid sequence (ADERNCFGQHILKMPSYTWVU*-) in uppercase.

* _msg.payload.information_ : this property includes an structured object with data about the sequence information.
   * _msg.payload.information.db_ : Original information about the database.
   * _msg.payload.information.id_ : Original information about the id of the data.
   * _msg.payload.information.infodata_ : Relevant information data depending on the db if any.
   * _msg.payload.information.extradata_: Any extra data from the information header of the FASTA file if any.
