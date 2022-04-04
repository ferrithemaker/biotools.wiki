**Description**: 

This node parses the msg.payload object to create a FASTA format structure, ready to be written by the `write file` Node-RED node.

**Input**:

The input Node-RED msg.payload property must include an object with 3 properties:

* _msg.payload.sequence_ : this string type property can include a nucleotide sequence (ACTGUNKSYMWRBDHV-) in uppercase.

* _msg.payload.protein_ : this string type property can include an amino acid sequence (ADERNCFGQHILKMPSYTWVU*-) in uppercase.

* _msg.payload.information_ : this property includes an structured object with data about the sequence information.
   * _msg.payload.information.db_ : Original information about the database.
   * _msg.payload.information.id_ : Original information about the id of the data.
   * _msg.payload.information.infodata_ : Relevant information data depending on the db if any.
   * _msg.payload.information.extradata_: Any extra data from the information header of the FASTA file if any.

The nucletodie and amino acid symobls are defined by IUB/IUPAC.

**Parameters**:

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Input_ : Type of data to be parsed to FASTA file. _**[nucleotide / protein]**_

**Outputs**:

* _msg.payload_ : This object contains the postprocessed FASTA formated data that will be injected to `write file` native Node-RED module.
