# Description of the biotools Node-RED package(s)

# Pre-requisites installation

To use the biotools Node-RED package you will need to install node.js and Node-RED software.

You can install node.js for you OS following the instructions from https://nodejs.org/es/

After installing the node.js Javascript runtime enviroment you need to download, install and start the Node-RED package itself following the instructions from https://nodered.org/docs/getting-started/

After starting the Node-RED instance you can access to the main Node-RED web interface accesing at http://localhost:1880/

# Installation of the biotools package

After running the local Node-RED instance you will be able to install any of the Node-RED contrib packages from the Manage Palette option of the main menu (upper right corner of the screen).

You must install _node-red-contrib-biotools_ package. This is the main package of the biotools project.

After installing the _node-red-contrib-biotools_ you will have all the biotools nodes available on the Node-RED modules / nodes section (left section of the screen)

# Documetation (biotools main module)

## Introduction

The goal of this project is the development of a genetic's related bioinfomatics toolkit based on Node-RED software. This toolkit (biotools) includes several modules and nodes, allowing the integration with more than 3000 existing Node-RED flows. 

## Functionalities

## Modules and Nodes

### Main biotools module

_node-red-contrib-biotools_

**Nodes**



### Raw preprocessing

**Description**:

This node reads and parses a unformated nucleotide or amino acid sequence.

**Input**:

**Outputs**:

**Parameters**:

### Fasta reading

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

### GenBank reading

**Description**: 

This node reads and parses a GenBank format file.

**Input**:

**Outputs**:

**Parameters**:

### Reverse

**Description**:

This node returns a reverse sequence of the original nucleotide sequence.

**Input**:

**Outputs**:

**Parameters**:

### Complement

**Description**:

This node returns the complementary sequence of the original nucleotide sequence.

**Input**:

**Outputs**:

**Parameters**:

### Transcription

**Description**:

This node returns the RNAm transcription sequence of the original DNA sequence.

**Input**:

**Outputs**:

**Parameters**:

### Translation

**Description**:

This node returns de amino acid translation of the original RNAm sequence.

The traslation procedure will silenty igonore degenerated base symobols to avoid multiple amino acid sequences.

**Input**:

**Outputs**:

**Parameters**:

### Is degenerate

**Description**:

This node checks of the original sequence of nucleotides contains degenerate base symbols. 

**Input**:

The original sequence is expected on msg.payload.sequence.

**Outputs**:

2 outputs:

- First output: if sequence contanins degenerate base symbols, the msg.payload.sequence is redirected to the first output.
- Second output: if sequence not contanins degenerate base symbols, the msg.payload.sequence is redirected to the second output.

**Parameters**: