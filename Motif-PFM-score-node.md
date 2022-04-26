**Description**: 

This node calculates the score of binding sites between a JASPAR PFM (Position Frequency Matrix) matrix and a nucleotide sequence

**Input**:

This node requieres two different input nodes. Each input node requieres a diferent Id parameter.

* _msg.payload.PFMArray_ : The PFM array from the JASPAR PFM file (https://jaspar.genereg.net/docs/#raw-pfm-format)

* _msg.payload.sequence: Nucleotide sequence string.

**Parameters**:

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _MinScore_ : Defines a minimum score threshold.

**Outputs**:

The output Node-RED msg.payload property includes an object with 3 properties:

msg.payload = {"sequence":data_sequence,"PFMArray":data_pfm,"score":output_score};

* _msg.payload.sequence_ : the original nucleotide sequence.

* _msg.payload.PFMArray_ : the original PFM array from the JASPAR PFM file.

* _msg.payload.score_ : the moif score using the PWM (Position Weight Matirx) method.