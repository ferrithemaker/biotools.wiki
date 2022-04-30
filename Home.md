# Description of the biotools Node-RED package(s)

# Pre-requisites installation

To use the biotools Node-RED package you will need to install node.js and Node-RED software.

You can install node.js for you OS following the instructions from https://nodejs.org/es/

After installing the node.js Javascript runtime enviroment you need to download, install and start the Node-RED package itself following the instructions from https://nodered.org/docs/getting-started/

After starting the Node-RED instance you can access to the main Node-RED web interface accesing at http://localhost:1880/

# Installation of the biotools package

After running the local Node-RED instance you will be able to install any of the Node-RED contrib packages from the Manage Palette option of the main menu (upper right corner of the screen).

You can install any of the available packages (_node-red-contrib-biotools_ / _node-red-contrib-biotools-sequence_ / _node-red-contrib-biotools-analysis_. The installation of all three packages is recomended.

After installing the _node-red-contrib-biotools_ you will have all the biotools nodes available on the Node-RED modules / nodes section (left section of the screen)

# Documetation (biotools main module)

## Introduction

The goal of this project is the development of a genetic's related bioinfomatics toolkit based on Node-RED software. This toolkit (biotools) includes several genetics related bioinformatics modules and nodes, also allowing the integration with more than 3000 existing Node-RED modules. 

## Functionalities

This package is a node-red module implementing bioinformatic tools such as:

- RAW sequence preprocessing. (node-red-contrib-biotools package)
- FASTA file reading, writing and parsing. (node-red-contrib-biotools package)
- JASPAR PFM file reading and parsing. (node-red-contrib-biotools package)
- Genbank file reading and parsing. (node-red-contrib-biotools package)
- Sequence type detection. (node-red-contrib-biotools-sequence package)
- Nucleotide counting. (node-red-contrib-biotools-analysis package) 
- Reverse sequencing. (node-red-contrib-biotools-sequence package)
- Complementary sequence. (node-red-contrib-biotools-sequence package)
- Transcription. (node-red-contrib-biotools-biotools-sequence package) 
- Translation. (node-red-contrib-biotools-biotools-sequence package)
- Sequence management. (node-red-contrib-biotools-sequence package)
- Hamming distance. (node-red-contrib-biotools-analysis package)
- Transition / transversion ratio. (node-red-contrib-biotools-analysis package)
- Alignment analysis (needleman-wunsch algorithm) (node-red-contrib-biotools-ana
lysis package)
- Motif scores based on PFM matrix. (node-red-contrib-biotools-analysis package)

This package is a beta version for testing only purposes and there is no guarantee that the results will be accurate. 

It may contain errors, the author assumes no responsibility or liability for any errors or omissions in the content of this project. 

The information contained in this project is provided on an "as is" basis with no guarantees of completeness, accuracy, usefulness or timeliness.

https://github.com/ferrithemaker/biotools/issues

## Modules and Nodes

The biotools modules available are:

- Module name on npm or Node-RED module repository: [node-red-contrib-biotools](https://github.com/ferrithemaker/biotools/wiki/Module:-node‐red‐contrib‐biotools). _Data input / output and parsing_.

- Module name on npm or Node-RED module repository: [node-red-contrib-biotools-sequence](https://github.com/ferrithemaker/biotools/wiki/Module:-node‐red‐contrib‐biotools‐sequence). _Sequence management_.

- Module name on npm or Node-RED module repository: [node-red-contrib-biotools-analysis](https://github.com/ferrithemaker/biotools/wiki/Module:-node‐red‐contrib‐biotools‐analysis). _Genomic sequence analysis_.


### Appendices

**FASTAs NCBI supported types**


| Type | Format |
| ---- | ------ |
| local (i.e. no database reference) | lcl\|integer lcl\|string |
| GenInfo backbone seqid | bbs\|integer |
| GenInfo backbone moltype | bbm\|integer |
| GenInfo import ID | gim\|integer |
| GenBank | gb\|accession\|locus |
| EMBL | emb\|accession\|locus |
| PIR | pir\|accession\|name |
| SWISS-PROT | sp\|accession\|name |
| patent | pat\|country\|patent\|sequence-number |
| pre-grant patent | pgp\|country\|application-number\|sequence-number |
| RefSeq | ref\|accession\|name |
| general database reference (a reference to a database that's not in this list) | gnl\|database\|integer gnl\|database\|string |
| GenInfo integrated database | gi\|integer |
| DDBJ | dbj\|accession\|locus |
| PRF | prf\|accession\|name |
| PDB | pdb\|entry\|chain |
| third-party GenBank |	tpg\|accession\|name |
| third-party EMBL | tpe\|accession\|name |
| third-party DDBJ | tpd\|accession\|name |
| TrEMBL | tr\|accession\|name |


**Nucleic acid notation by IUPAC/IUB**


| Nucleic Acid Code | Meaning | Mnemonic | Degenerate |
| ----------------- | ------- | -------- | ---------- |
| A | A | Adenine | No |
| C | C | Cytosine | No |
| G | G | Guanine | No |
| T | T | Thymine | No |
| U | U | Uracil | No |
| R | A or G (I) | puRine | Yes |
| Y | C, T or U	| pYrimidines | Yes |
| K | G, T or U | bases which are Ketones | Yes |
| M | A or C | bases with aMino groups | Yes |
| S | C or G | Strong interaction | Yes |
| W | A, T or U | Weak interaction | Yes |
| B | not A (i.e. C, G, T or U) | B comes after A | Yes |
| D | not C (i.e. A, G, T or U) | D comes after C | Yes |
| H | not G (i.e., A, C, T or U) | H comes after G | Yes |
| V | neither T nor U (i.e. A, C or G) | V comes after U | Yes |
| N | A C G T U | Nucleic acid | Yes |
| - | gap of indeterminate length | | | 	


**Amino acid notation by IUPAC/IUB**

| Amino Acid Code | Meaning |
| --------------- | ------- |
| A | Alanine |
| B | Aspartic acid (D) or Asparagine (N) |
| C | Cysteine |
| D | Aspartic acid |
| E | Glutamic acid |
| F | Phenylalanine |
| G | Glycine |
| H | Histidine |
| I | Isoleucine |
| J | Leucine (L) or Isoleucine (I) |
| K | Lysine |
| L | Leucine |
| M | Methionine/Start codon |
| N | Asparagine |
| O | Pyrrolysine (rare) |
| P | Proline | 
| Q | Glutamine |
| R | Arginine |
| S | Serine |
| T | Threonine |
| U | Selenocysteine (rare) |
| V | Valine |
| W | Tryptophan |
| Y | Tyrosine |
| Z | Glutamic acid (E) or Glutamine (Q) |
| X | any |
| * | translation stop |
| - | gap of indeterminate length |

**Recomended Node-RED complementary nodes**

- storage: `read file` (core)

Reads the contents of a file as either a string or binary buffer.

- storage: `write file` (core)

Writes _msg.payload_ to a file, either adding to the end or replacing the existing content. Alternatively, it can delete the file.

- sequence: `split` (core)

Splits a message into a sequence of messages.

_Check the **help node** option from Node-RED user interface for more information about the Node-RED nodes._

