# Running geneid

### Table of contents:

[INDEX](./../index.html) ·. [FASTA format](#fasta) ·. [General considerations](#main) ·. [geneid command line options](#menu) ·. [geneid output formats](#output) ·. [Samples](#samples) ·. [Multi-fasta files](#multi)

## FASTA format

geneid input sequences must be in FASTA format:  

FASTA sequence files show this structure:  

\>NAME OR IDENTIFIER OF SEQUENCE
ATCGTACAGCTAGCTAGCTACGTACG
TCGTACGATCGATCGTAGCATCACGA
GGTCAGCATCTAGCACATCACACAGC
CTATCAGCTAGCATCGATCGCATCGA
... 

Usually Fasta lines are 60 chars long but this is not mandatory.

  

  

## General considerations

To run geneid, type geneid \[options\] sequence\_file where sequence\_file is a FASTA formatted DNA sequence. Predictions are sent to the standard output. In addition, the program requires an organism specific parameters file (which can be broadly used within the phylogenetic group to which organism belongs. For instance, the human file may be used as well to predict genes in genomic sequences from vertebrates).The directory params contains several files for different organisms.  

The parameters file may be speficied in three different ways:

1.  By default, geneid will try to find a default file called param.default which must be in the same directory that the binary.
2.  Through the enviromental var GENEID, defining the path.
3.  Using the command line option geneid -P file .

  

  

## Geneid command line options

Selection of genomic elements to display

| Flag | Action |
| --- | --- |
| b | Display best Start codons found on sequence |
| d | Display best Donor sites found on sequence |
| a | Display best Acceptor sites found on sequence |
| e | Display best Stop codons found on sequence |
| f | Display best First exons found on sequence |
| i | Display best Internal exons found on sequence |
| t | Display best Terminal exons found on sequence |
| s | Display best Single genes found on sequence |
| x | Display best exons (all) found on sequence |
| z | Display Open Reading Frames found on sequence \[see -Z\] |
| D | Display genomic sequence in predicted genes |

  
## Selection of output format

| Flag | Action |
| --- | --- |
| - | Geneid Format |
| G | Gff format |
| X | Extended format (gff or geneid) |
| M | XML output (see -m) |
| m | See DTD for XML output |


## Control prediction engine

| Flag | Action |
| --- | --- |
| - | Predictions in both strands of sequence |
| W | Predictions only in forward strand of sequence |
| C | Predictions only in reverse strand of sequence |
| o | Only signal and exon prediction (gene assembling disabled) |
| F | Force prediction of a complete gene |
| O | Only gene assembling (exons provided from file) |
| Z | Switch ORF searching on |
| o | Only signal and exon prediction (gene assembling disabled) |
| F | Force prediction of a complete gene |


## Re-annotation of sequences

| Flag | Action |
| --- | --- |
| R | Include annotations (evidences) provided from file |
| S | Use homology to protein information (SR) provided from file |
  

## Statistical model

| Flag | Action |
| --- | --- |
| P | Provide a new parameter file |
| E | Increase/decrease exon weight value |


## Miscellanea

| Flag | Action |
| --- | --- |
| v | Display information during geneid running |
| B | Show memory requirements |
| h | Show list of available options |


geneid output formats:

Click over every available format to see a detailed description:

####   · [geneid format](https://github.com/Victorg1999/geneid/wiki/Geneid-Format)
####   · [gff format](https://github.com/Victorg1999/geneid/wiki/GFF-Format)
####   · [xml format](https://github.com/Victorg1999/geneid/wiki/XML-Format)
####   · [extended format (geneid and gff formats)](https://github.com/Victorg1999/geneid/wiki/Extended-Format)

  

  

## Samples

Click over every example to see the corresponding output:

####   · [Prediction of acceptor splice sites](https://github.com/Victorg1999/geneid/wiki/Acceptor)
####   · [Prediction of exons](https://github.com/Victorg1999/geneid/wiki/Geneid-Samples)
####   · [Gene prediction](https://github.com/Victorg1999/geneid/wiki/Gene-Prediction)
####   · [External information 1: annotations](https://github.com/Victorg1999/geneid/wiki/Re-annotation)
####   · [External information 2: sequence homology](https://github.com/Victorg1999/geneid/wiki/Sequence-Homology)

This the sequence used to generate these outputs: [test.fa](./sequence/test.fa)

  

  

## Multi-fasta files

geneid can process files containing more than one FASTA sequence. Moreover, external information as annotations and HSPs can be provided for every sequence. **Requirement**: records belonging to the same Locus must be sorted by first position.  

Click over every example to see the corresponding output:

*   [Multi-fasta file](./sequence/5seqs.fa)
*   [Multi-fasta annotations](./sequence/tmp.evi)
*   [Multi-fasta homology information](./sequence/tmp.hsp)


[Previous Chapter](https://github.com/Victorg1999/geneid/wiki/Chapter-3) ·. [Next Chapter](https://github.com/Victorg1999/geneid/wiki/Chapter-5)  

[Back to top](#top)
  

Enrique Blanco Garcia © 2003