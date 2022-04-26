**Description**: 

This node reads and parses a GenBank format file. 

**Input**:

* _msg.payload_ : string from text file with compatible GenBank format. http://quma.cdb.riken.jp/help/gbHelp.html

**Parameters**:

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Input_ : Type of data from read from GenBank file. _**[origin / features]**_

* _Seq. number_ : In case of feature input, the number of the CDS data structure to be parsed. _(default: 1)_ 

* _Id_ : Defines a custom _Id_ for the node (this parameter is not releated with _Name_ parameter). This Id is requiered if this node is used as an input for a node with two inputs.

**Outputs**:

The output Node-RED msg.payload property includes an object with 4 properties:

* _msg.payload.id_ : the id defined at the _Id_ parameter.

* _msg.payload.sequence_ : this string type property can include a nucleotide sequence (ACTGUNKSYMWRBDHV-) in uppercase (if origin input has been selected).

* _msg.payload.protein_ : this string type property can include an amino acid sequence (ADERNCFGQHILKMPSYTWVU*-) in uppercase (if features input has been selected).

* _msg.payload.information_ : this property includes an structured object with data about the sequence information.
   * if _**origin**_ input is selected : Information gets the LOCUS string from Genbank File. 
   * if _**features**_ input is selected : Information gets the _protein_id_ property from the specific feature requested. 