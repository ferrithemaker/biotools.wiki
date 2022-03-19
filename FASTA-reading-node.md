**Description**: 

This node reads and parses a FASTA format file.

**Input**:

* _msg.payload_ : string from text file with compatible FASTA format (https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp)

**Parameters**:

* _input_ : type of data from FASTA file. [nucleotide / protein]

* _seq. number_ : In case of multiFASTA file, select the FASTA data structure to be parsed _(default: 1)_. 

**Outputs**:

The output Node-RED msg.payload property includes an object with 3 properties:

* _msg.payload.sequence_ : this string type property can include a nucleotide sequence (ACTGUNKSYMWRBDHV-) in uppercase.

* _msg.payload.protein_ : this string type property can include an amino acid sequence (ADERNCFGQHILKMPSYTWVU*-) in uppercase.

* _msg.payload.information_ : this property includes an structured object with data about the sequence information.
   * _msg.payload.information.db_ : 
   * _msg.payload.information.id_ :
   * _msg.payload.information.infodata_ :
   * _msg.payload.information.extradata_:

The nucletodie and amino acid symobls are defined by IUB/IUPAC.

In most cases, not all the properties will be set up after the node execution, it depends on node functionality, check each node documentation for further and more detailed information.