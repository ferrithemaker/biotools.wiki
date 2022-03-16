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

This package is a node-red module implementing bioinformatic tools such as:

- RAW sequence preprocessing.
- FASTA file reading and parsing.
- Genbank file reading and parsing.
- Reverse sequencing.
- Complementary sequence (Parameters: ADN / ARN).
- Transcription.
- Translation.

This package is an alpha version for testing only purposes and there is no guarantee that the results will be accurate. 

It may contain errors, the author assumes no responsibility or liability for any errors or omissions in the content of this project. 

The information contained in this project is provided on an "as is" basis with no guarantees of completeness, accuracy, usefulness or timeliness.

https://github.com/ferrithemaker/biotools/issues

## Modules and Nodes

### Main biotools module

_node-red-contrib-biotools_

**Nodes**

[Raw processing](https://github.com/ferrithemaker/biotools/wiki/Raw-preprocessing)

[FASTA reading](https://github.com/ferrithemaker/biotools/wiki/FASTA-reading)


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