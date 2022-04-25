
**Description**:

This node checks the alignment between two nucleotide sequences using the needleman-wunsch algorithm.

**Inputs** :

This node requieres two different input nodes. Each input node requieres a diferent _Id_ parameter.

Each input node requieres a data string of not degenerated nucletodide sequence at _msg.payload.sequence_ 

* _msg.payload.sequence_ : Original nucleotide sequence string. 

**Parameters** :

* _Name_ : Defines node custom name. Blank field means that the node has the default name.

* _Gap_ : Defines the _gap_ weight for alignment calculation.

* _Miss_ : Defines the _miss_ weight for alignment calculation.

* _Match_ : Defines the _match_ weight for alignment calculation.


**Outputs** :

* _msg.payload_ : The needleman-wunsch algorithm returns a two-dimensional array as **_ [ [headA, outA],[headB, outB], ['aln', alignment],['score', z] ] _**