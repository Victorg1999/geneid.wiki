**Running geneid**

  

  

Table of contents:

1.  [FASTA format](#fasta-format)
2.  [General considerations](#general-considerations)
3.  [Geneid command line options](#geneid-command-line-options)
4.  [Geneid output formats](#geneid-output-formats)
    *   [geneid format](#geneid-format) (default)
    *   [gff output format](#gff-output-format)
5.  [Samples](#samples)
6.  [Multi-fasta files](#multi-fasta-files)
7.  [INDEX](https://github.com/Victorg1999/geneid/wiki)

  

  

# FASTA format

geneid input sequences must be in FASTA format:  

FASTA sequence files show this structure:  

\>NAME OR IDENTIFIER OF SEQUENCE
ATCGTACAGCTAGCTAGCTACGTACG
TCGTACGATCGATCGTAGCATCACGA
GGTCAGCATCTAGCACATCACACAGC
CTATCAGCTAGCATCGATCGCATCGA
... 

Usually Fasta lines are 60 chars long but this is not mandatory.

  

  
# General considerations

To run geneid, type geneid \[options\] sequence\_file where sequence\_file is a FASTA formatted DNA sequence. Predictions are sent to the standard output. In addition, the program requires an organism specific parameters file (which can be broadly used within the phylogenetic group to which organism belongs. For instance, the human file may be used as well to predict genes in genomic sequences from vertebrates).The directory params contains several files for different organisms.  

The parameters file may be speficied in three different ways:

1.  By default, geneid will try to find a default file called param.default which must be in the same directory that the binary.
2.  Through the enviromental var GENEID, defining the path.
3.  Using the command line option geneid -P file.

  

  

# Geneid command line options

Selection of genomic elements to display

Flag

Action

b

Display best Start codons found on sequence

d

Display best Donor sites found on sequence

a

Display best Acceptor sites found on sequence

e

Display best Stop codons found on sequence

f

Display best First exons found on sequence

i

Display best Internal exons found on sequence

t

Display best Terminal exons found on sequence

s

Display best Single genes found on sequence

x

Display best exons (all) found on sequence

z

Display Open Reading Frames found on sequence \[see -Z\]

D

Display genomic sequence in predicted genes

  

Selection of output format

Flag

Action

\-

geneid format

G

gff format

X

Extended format (gff or geneid)

M

XML output (see -m)

m

See DTD for XML output

  

Control prediction engine

Flag

Action

\-

Predictions in both strands of sequence

W

Predictions only in forward strand of sequence

C

Predictions only in reverse strand of sequence

o

Only signal and exon prediction (gene assembling disabled)

F

Force prediction of a complete gene

O

Only gene assembling (exons provided from file)

Z

Switch ORF searching on

  

Re-annotation of sequences

Flag

Action

R

Include annotations (evidences) provided from file

S

Use homology to protein information (SR) provided from file

  

Statistical model

Flag

Action

P

Provide a new parameter file

E

Increase/decrease exon weight value

  

Miscellanea

Flag

Action

v

Display information during geneid running

B

Show memory requirements

h

Show list of available options

  

  

# Geneid output formats

Click over every available format to see a detailed description:
*   [geneid format](#geneid-format) (default)
*   [gff output format](#gff-output-format)
*   [xml format](./formats_html/xml.html)
*   [extended format (geneid and gff formats)](./formats_html/extended.html)

# Geneid Format

div.bulk { text-align: justify } geneid docs  

geneid output format (Description)  

Gene extracted from human Chromosome 22 predictions (geneid format)

**

\# Gene 10 (Forward). 5 exons. 787 aa. Score = 39.46
   First 13358069 13358945 18.58 + 0 1  5.78  3.15 45.54  0.00 AA   1:293 gene\_10
Internal 13359480 13359693  1.17 + 2 2 \-2.83  0.56 18.82  0.00 AA 293:364 gene\_10
Internal 13359779 13360175  4.51 + 1 0  0.30 -1.47 26.77  0.00 AA 364:496 gene\_10
Internal 13368380 13368662  8.38 + 0 1  3.02  2.87 25.87  0.00 AA 497:591 gene\_10
Terminal 13370754 13371343  6.83 + 2 0  6.09  0.00 21.71  0.00 AA 591:787 gene\_10
 \>chr22|geneid\_v1.2\_predicted\_protein\_10|787\_AA
MALHSPQYIFGDFSPDEFNQFFVTPRSSVELPPCSGTVLCGTQAGDKLPDGQEYRRIEFG
VNEVIEPSDTLLRTPSYSISSTLNPQAPEFILGCTASKTTPDGITKEASYGSIDQYPGCA
LALDGSSSVEAEVLENDGVSGGLGQRERKKKKKQPPGYYSCLKDGGDDSISTEALVNGHA
NSAVPNSVSAEDAEFMGDMPPSVTPRTFDSPQNSTDSVSDIVPDSPFPGALGSDTGTAGQ
QEGGPGVDFGQSCFPAGAGRDTLSRTAGAQPCVGTDTTENLGVANGQILESSVNKSSLSE
KDRQEDAEEYLGFILNGLHEEMLNLKKLLSPNNEKRAISNGPKNQSMKKSKKNKVKEARM
NGNKSVVYQQSAKESATLQPFFTLQLDIQSDKIRTVQDALESLVARESVQGYTTKTEQEV
EKSRRVTLEKLPPVLVLHLKRFVYEKTGGARSLLNILWTWKLVKNCFLQGLKIRILNATE
PIGSLQWSTITATVRRRSVPWLASESPGLPQRPPRPPAAPALTTGPDVPAAAAGSACAMG
LPTLEFSDYYLDSPDFRERLQCHQIELERTNKFIKELIKDGSLLTGALRTEQNSTTKSAF
CQPREKSGGIPWIATQSSNGQKSLGLWTTNPESSSREDATKTDAESDCQSVASVTSPGDV
SPPIDLVKKGPYGLSGLKRASASSLRSISAAEGNISYSGSIQSLTSVGSKETPKASNPDL
PPKMCRRLRLDTTSSNGYQRPGSVVAAKAQLFENVGSPKPVSSGHQAKAMYSYKGEHSVS
FPSHKE\*

**

  

  

Description of columns (geneid format)

Type

Type of predicted exon: First, Internal, Terminal or Single

Positions

Start and finish positions of current exon

Score

Score (reliability) of this exon

Strand

Reading sense: forward or reverse

Frame

Left uncomplete codon length in this exon

Remainder

Right uncomplete codon length in this exon

Partial scores:

Scores (log likelihood) from:

*   Score for both signals defining exon
*   Protein coding potential (exon content)
*   Homology information score (blast HSPs): provided by user

AA

Amino acids corresponding to the exon translation

Key

Gene identifier


  

<<<<<<< HEAD

Description of columns (Geneid Format)

Type

Type of predicted exon: First, Internal, Terminal or Single

Positions

Start and finish positions of current exon

Score

Score (reliability) of this exon

Strand

Reading sense: forward or reverse

Frame

Left uncomplete codon length in this exon

Remainder

Right uncomplete codon length in this exon

Partial scores:

Scores (log likelihood) from:

*   Score for both signals defining exon
*   Protein coding potential (exon content)
*   Homology information score (blast HSPs): provided by user

AA

Amino acids corresponding to the exon translation

Key

Gene identifier



\======= >>>>>>> parent of fd21d1a7... Ok

div.bulk { text-align: justify } geneid docs  

# Gff output format  

Gene extracted from a human prediction (gff format)

**\# Gene 2 (Reverse). 3 exons. 493 aa. Score = 25.25
cons.x8bisXs.970911  geneid\_v1.2 Terminal 21839 22922  18.37 \-  1  gene\_2
cons.x8bisXs.970911  geneid\_v1.2 Internal 23679 24029   7.99 \-  1  gene\_2
cons.x8bisXs.970911  geneid\_v1.2 First    30732 30775  \-1.11 \-  0  gene\_2** 
 

Description of columns (gff format)

Locus

DNA Sequence locusname

Source

Prediction program which produced this file

Type

Type of predicted exon: First, Internal, Terminal or Single

Positions

Start and finish positions of current exon

Score

Score (reliability) of this exon

Strand

Reading sense: forward or reverse

Frame

Left uncomplete codon length in this exon

Key

Gene identifier

To see more details about gff format, [click here](http://www.sanger.ac.uk/Software/formats/GFF/GFF_Spec.shtml)


# Samples

Click over every example to see the corresponding output:

*   [Prediction of acceptor splice sites](./samples_html/acceptors.html)
*   [Prediction of exons](./samples_html/exons.html)
*   [Gene prediction](./samples_html/genes.html)
*   [External information 1: annotations](./samples_html/evidences.html)
*   [External information 2: sequence homology](./samples_html/sr.html)

This the sequence used to generate these outputs: [test.fa](./sequence/test.fa)

  

  

# Multi-fasta files

geneid can process files containing more than one FASTA sequence. Moreover, external information as annotations and HSPs can be provided for every sequence. **Requirement**: records belonging to the same Locus must be sorted by first position.  

Click over every example to see the corresponding output:

*   [Multi-fasta file](./sequence/5seqs.fa)
*   [Multi-fasta annotations](./sequence/tmp.evi)
*   [Multi-fasta homology information](./sequence/tmp.hsp)



[Back to top](#top)

[Previous Chapter](https://github.com/Victorg1999/geneid/wiki/Chapter-3) · . [Next Chapter](https://github.com/Victorg1999/geneid/wiki/Chapter-5)

Enrique Blanco Garcia © 2003