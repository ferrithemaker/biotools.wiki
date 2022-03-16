# Fasta reading

**Description**: 

This node reads and parses a FASTA format file.

**Input**:

**Outputs**:

The output Node-RED msg.payload property includes an object with 3 properties:

* msg.payload.sequence: this string type property can include a nucleotide sequence (ACTGUNKSYMWRBDHV-) in uppercase.

* msg.payload.protein: this string type property can include an amino acid sequence (ADERNCFGQHILKMPSYTWVU*-) in uppercase.

* msg.payload.information: this property includes an structured object with data about the sequence information.
   * msg.payload.information.db: 
   * msg.payload.information.id:
   * msg.payload.information.infodata:
   * msg.payload.information.extradata:

The nucletodie and amino acid symobls are defined by IUPAC.

In most cases, not all the properties will be set up after the node execution, it depends on node functionality, check each node documentation for further and more detailed information.

**Parameters**: