# Description of the biotools Node-RED package(s)

# Installation

# Configuration

# Documetation (biotools main module)

## Data structure

the msg.payload property. The msg.payload property includes an object with 3 string-type properties.

* msg.payload.sequence: this string type property can include a nucleotide sequence (actgu) in lowercase.

* msg.payload.protein: this string type property can include an amino acid sequence (ADERNCFGQHILKMPSYTWVU-) in uppercase.

* msg.payload.information: this property can handle a raw string type data or an object of more detailed information (refer to specific node documentation for more details)

In most cases, not all the properties will be set up after the node execution, it depends on node functionality, check each node documentation for further and more detailed information.

## Nodes

### Raw preprocessing

**Description**:

**Input**:

**Outputs**:

**Parameters**:

### Fasta reading

**Description**:

**Input**:

**Outputs**:

**Parameters**: