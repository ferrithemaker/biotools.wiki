**Description**: 

This node reads and parses a FASTA format file.

**Input**:

* _msg.payload_ : string from text file with compatible FASTA format (https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp)

**Parameters**:

* _input_ : Type of data from FASTA file. [nucleotide / protein]

* _seq. number_ : In case of multiFASTA file, the number of the FASTA data structure to be parsed _(default: 1)_. 

**Outputs**:

The output Node-RED msg.payload property includes an object with 3 properties:

* _msg.payload.sequence_ : this string type property can include a nucleotide sequence (ACTGUNKSYMWRBDHV-) in uppercase.

* _msg.payload.protein_ : this string type property can include an amino acid sequence (ADERNCFGQHILKMPSYTWVU*-) in uppercase.

* _msg.payload.information_ : this property includes an structured object with data about the sequence information.
   * _msg.payload.information.db_ : Original information about the database.
   * _msg.payload.information.id_ : Original information about the id of the data.
   * _msg.payload.information.infodata_ : Relevant information data depending on the db.
   * _msg.payload.information.extradata_: Any extra data from the information header of the FASTA file.

The nucletodie and amino acid symobls are defined by IUB/IUPAC.

In most cases, not all the properties will be set up after the node execution, it depends on node functionality, check each node documentation for further and more detailed information.