**Running geneid**

  

  

Table of contents:

1.  [FASTA format](#fasta-format)
2.  [General considerations](#general-considerations)
3.  [Geneid command line options](#geneid-command-line-options)
4.  [Geneid output formats](#geneid-output-formats)
    *   [Geneid format](#geneid-format) (default)
    *   [Gff output format](#gff-output-format)
    *   [Xml output format](#xml-output-format)
    *   [Geneid extended output format](#geneid-extended-output-format)
5.  [Samples](#samples)
    *   [Prediction of acceptor splice sites](#prediction-of-acceptor-splice-sites)
    *   [Prediction of exons](#prediction-of-exons)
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
*   [Geneid format](#geneid-format) (default)
*   [Gff output format](#gff-output-format)
*   [Xml output format](#xml-output-format)
*   [Geneid extended output format](#geneid-extended-output-format)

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

div.bulk { text-align: justify } geneid docs  

# XML output format 

Gene extracted from a human prediction (XML format)

**<?xml version="1.0" ?>
<!DOCTYPE prediction SYSTEM "geneid.dtd">
 <prediction locus="AF100956\_AF027865" length="140000" source="geneid\_v1.2" 
    date="Thu Sep 27 12:52:58 2001" genes="10" score ="204.19">
...
   <gene idGene="AF100956\_AF027865.G5" strand ="fwd" exons="6" score="12.35">
      <exon idExon="AF100956\_AF027865.G5E1" type="First" frame="0" score="5.38">
         <site idSite="AF100956\_AF027865.G5E1S1" type="Start" position="65038" score="3.06" />
         <site idSite="AF100956\_AF027865.G5E1S2" type="Donor" position="65220" score="2.89" />
      </exon>
      <exon idExon="AF100956\_AF027865.G5E2" type="Internal" frame="0" score="-0.93">
         <site idSite="AF100956\_AF027865.G5E2S1" type="Acceptor" position="65872" score="2.58" />
         <site idSite="AF100956\_AF027865.G5E2S2" type="Donor" position="66019" score="0.44" />
      </exon>
      <exon idExon="AF100956\_AF027865.G5E3" type="Internal" frame="2" score="-0.44">
         <site idSite="AF100956\_AF027865.G5E3S1" type="Acceptor" position="66210" score="2.20" />
         <site idSite="AF100956\_AF027865.G5E3S2" type="Donor" position="66321" score="3.78" />
      </exon>
      <exon idExon="AF100956\_AF027865.G5E4" type="Internal" frame="1" score="2.57">
         <site idSite="AF100956\_AF027865.G5E4S1" type="Acceptor" position="66774" score="2.22" />
         <site idSite="AF100956\_AF027865.G5E4S2" type="Donor" position="66903" score="3.50" />
      </exon>
      <exon idExon="AF100956\_AF027865.G5E5" type="Internal" frame="0" score="4.80">
         <site idSite="AF100956\_AF027865.G5E5S1" type="Acceptor" position="67344" score="2.54" />
         <site idSite="AF100956\_AF027865.G5E5S2" type="Donor" position="67548" score="1.45" />
      </exon>
      <exon idExon="AF100956\_AF027865.G5E6" type="Terminal" frame="2" score="0.97">
         <site idSite="AF100956\_AF027865.G5E6S1" type="Acceptor" position="67811" score="4.31" />
         <site idSite="AF100956\_AF027865.G5E6S2" type="Stop" position="67899" score="0.00" />
      </exon>
      <protein length="289">
        MALLDLCGAARGQRPEWAALDAGSGGRSDPGHYSFSAQAPELALPRGMQVRTVGRSGEMQ
        EPTAFLRSFGGDQERNVQIEMAHGTTTLAFKFQHGVIVAVDSRATAGSYISSLRMNKVIE
        INPYLLGTMSGCAADCQYWERLLAKECRLYYLRNGERISVSAASKLLSNMMLQYRGMGLS
        MGSMICGWDKKGPGLYYVDDNGTRLSGQMFSTGSGNTYAYGVMDSGYRQDLSPEEAYDLG
        RRAIAYATHRDNYSGGVVNMYHMKEDGWVKVESSDVSDLLYKYGEAAL\*
      </protein>
   </gene>
...
</prediction>** 


Description of columns (gff format)

XML headers

XML Version and DTD used

Prediction

Prediction as a collection of genes

Gene

Gene as a collection of exons

Exon

Gene as a couple of sites

Site

Splice site or transcription signal description

Key

Predicted protein

To see more details about XML format, [click here](http://www.w3.org/XML/)

# Geneid extended output format  

Gene extracted from a human prediction (geneid eXtended format)

**\# Gene 7 (Reverse). 3 exons. 476 aa. Score = 47.50
    Stop    91832    91834       0.00   \-       ATAA
Terminal    91832    92551      30.56   \- 0 0   0.00  3.93   84.26  0.00   AA 237:476 gene\_7
Acceptor    92551    92552       3.93   \-       GCGGTGGTGCGGCTGTCCCCGCAGGTG
   Donor    93982    93983       1.23   \-       AAGGTATCT
Internal    93983    94263       9.83   - 2 0   1.23  2.79   32.30  0.00   AA 143:236 gene\_7
Acceptor    94263    94264       2.79   \-       AGCTGTGAACTGTTTGTTTGCTAGGGT
   Donor    95208    95209       2.52   \-       AAGGTAACC
   First    95209    95635       7.11   - 0 1   2.52  -1.55  30.08  0.00   AA   1:143 gene\_7
   Start    95633    95635      \-1.55   \-       TTTAGAAAGCTGAGATGATG
 \>L1084|geneid\_v1.1\_predicted\_protein\_7|476\_AA
MMERIRKEMILMERGLHSPTAGKRFSSLSDSAGGAVLEALENSQHPARLSPRLPSAPLHG
ALGDLPAKGKFEIDTLFNLQHPSSESTVSSEIASATESRKKPSHYSEAAAEADMSSDVEV
GCSALRSPSGLGAAPLKENNAKGYTESGSVAGTTTSASGSGLGSLHGGGGGGNSGAAALG
GSGSGSGADQVRRYRTAFTREQIARLEKEFYRENYVSRPRRCELAAALNLPETTIKVWFQ
NRRMKDKRQRLAMSWPHPADPSFYTYMMTHAAATGSLPYPFHSHVPLHYYPHVGVTAAAA
AAAASGAAAAASSPFATSIRPLDTFRALSHPYSRPELLCSFRHPGLYQAPAAAAGLNSAA
SAAAAAAAAAAAASSAAAAGAPPSGSSAPCSCLSCHSSQSAAAAAAAAAAALGSRGGGGS
GGGGGGGAGTAGGSDFGCSAAAPRSESGFLPYSAAVLSKTAVSPPDQRDEAPLTR\*** 

  

  

Description of columns (geneid eXtended format)

Exon type

Type of predicted exon: First, Internal, Terminal or Single

Signal type

Type of predicted signal: Acceptor, Donor, Start or Stop codon

Positions

Start and finish positions of current exon and signals

Score

Score (reliability) of exon and signals

Strand

Reading sense: forward or reverse

Frame

Left uncomplete codon length in this exon

Remainder

Right uncomplete codon length in this exon

Partial scores (exons):

Scores (log likelihood) from:

*   Score for both signals defining exon
*   Protein coding potential (exon content)
*   Homology information score (SR regions): provided by user

AA

Amino acids corresponding to the exon translation

Key

Gene identifier



# Samples

Click over every example to see the corresponding output:

*   [Prediction of acceptor splice sites](#prediction-of-acceptor-splice-sites)
*   [Prediction of exons](#prediction-of-exons)
*   [Gene prediction](./samples_html/genes.html)
*   [External information 1: annotations](./samples_html/evidences.html)
*   [External information 2: sequence homology](./samples_html/sr.html)

This the sequence used to generate these outputs: [test.fa](./sequence/test.fa)

# Prediction of acceptor splice sites

_**1\. geneid (default) format**_

\## date Thu Sep 27 15:21:50 2003
 source-version: geneid v 1.2 -- geneid@imim.es
 Sequence test - Length = 198285 bps
 Acceptors(+) predicted in sequence test: \[0,99999\]
Acceptor        1        2       0.40   +       \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*GATC
Acceptor        6        7      -0.01   +       \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*GATCAGGCT
Acceptor       60       61       2.21   +       GCATTCTTTTCTGCTTCAATTCAGTCC
Acceptor       83       84      -0.79   +       GTCCATCCCTGACCACCCACCCAGCCA
Acceptor      140      141       4.62   +       TCCTCCACCTTCCCACTCCCACAGCTA
Acceptor      151      152      -6.25   +       CCCACTCCCACAGCTAATCAGTAGCCA
Acceptor      164      165      -1.79   +       CTAATCAGTAGCCAAACCCTTTAGATT
Acceptor      229      230       0.87   +       TCCTCTAATTATGACTTAATTCAGGCT
Acceptor      272      273       2.02   +       TAAATTATTGCTGTATTGCTACAGGAG
Acceptor      275      276      -6.95   +       ATTATTGCTGTATTGCTACAGGAGTGG
Acceptor      316      317       1.17   +       ACTGTTCATCTTGGTATGCTATAGACT
Acceptor      328      329      -4.24   +       GGTATGCTATAGACTCTTGCCCAGCAG
Acceptor      331      332      -1.50   +       ATGCTATAGACTCTTGCCCAGCAGTTT
Acceptor      353      354       0.15   +       AGTTTTGCCTCAATTCTTTAAAAGCTC
Acceptor      359      360      -4.31   +       GCCTCAATTCTTTAAAAGCTCCAGTTC
Acceptor      383      384      -0.88   +       TTCATTGTTTGAAATATCAATCAGAAC
Acceptor      424      425       0.88   +       GCTAAAATGATTGTCATTCCCCAGTTT
Acceptor      450      451      -0.95   +       TTAATATCTCTATCATCTGCTAAGTAA
Acceptor      456      457      -5.79   +       TCTCTATCATCTGCTAAGTAAAAGCAA
Acceptor      478      479      -0.15   +       AGCAAGCTCCTCCTTGTGGCGTAGCAG
Acceptor      481      482      -0.48   +       AAGCTCCTCCTTGTGGCGTAGCAGGGC
...

**% bin/geneid -P param/human3iso.param -ao test.fa**

  

  

_**2\. gff format**_

** gff-version 2**
 date Thu Sep 27 15:24:22 2003
 source-version: geneid v 1.2 -- geneid@imim.es
 Sequence test - Length = 198285 bps
 Acceptors(+) predicted in sequence test: \[0,99999\]
test    geneid\_v1.2   Acceptor    1     2   0.40   +   .    # \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*GATC
test    geneid\_v1.2   Acceptor    6     7  -0.01   +   .    # \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*GATCAGGCT
test    geneid\_v1.2   Acceptor   60    61   2.21   +   .    # GCATTCTTTTCTGCTTCAATTCAGTCC
test    geneid\_v1.2   Acceptor   83    84  -0.79   +   .    # GTCCATCCCTGACCACCCACCCAGCCA
test    geneid\_v1.2   Acceptor  140   141   4.62   +   .    # TCCTCCACCTTCCCACTCCCACAGCTA
test    geneid\_v1.2   Acceptor  151   152  -6.25   +   .    # CCCACTCCCACAGCTAATCAGTAGCCA
test    geneid\_v1.2   Acceptor  164   165  -1.79   +   .    # CTAATCAGTAGCCAAACCCTTTAGATT
test    geneid\_v1.2   Acceptor  229   230   0.87   +   .    # TCCTCTAATTATGACTTAATTCAGGCT
test    geneid\_v1.2   Acceptor  272   273   2.02   +   .    # TAAATTATTGCTGTATTGCTACAGGAG
test    geneid\_v1.2   Acceptor  275   276  -6.95   +   .    # ATTATTGCTGTATTGCTACAGGAGTGG
test    geneid\_v1.2   Acceptor  316   317   1.17   +   .    # ACTGTTCATCTTGGTATGCTATAGACT
test    geneid\_v1.2   Acceptor  328   329  -4.24   +   .    # GGTATGCTATAGACTCTTGCCCAGCAG
test    geneid\_v1.2   Acceptor  331   332  -1.50   +   .    # ATGCTATAGACTCTTGCCCAGCAGTTT
test    geneid\_v1.2   Acceptor  353   354   0.15   +   .    # AGTTTTGCCTCAATTCTTTAAAAGCTC
test    geneid\_v1.2   Acceptor  359   360  -4.31   +   .    # GCCTCAATTCTTTAAAAGCTCCAGTTC
test    geneid\_v1.2   Acceptor  383   384  -0.88   +   .    # TTCATTGTTTGAAATATCAATCAGAAC
test    geneid\_v1.2   Acceptor  424   425   0.88   +   .    # GCTAAAATGATTGTCATTCCCCAGTTT
test    geneid\_v1.2   Acceptor  450   451  -0.95   +   .    # TTAATATCTCTATCATCTGCTAAGTAA
test    geneid\_v1.2   Acceptor  456   457  -5.79   +   .    # TCTCTATCATCTGCTAAGTAAAAGCAA
test    geneid\_v1.2   Acceptor  478   479  -0.15   +   .    # AGCAAGCTCCTCCTTGTGGCGTAGCAG
...  

**% bin/geneid -P param/human3iso.param -aoG test.fa**

# Prediction of exons

1\. geneid (default) format

** date Thu Sep 27 15:31:03 2003**
 **source-version: geneid v 1.2 -- geneid@imim.es**
 **Sequence test - Length = 198285 bps**
**Exons(x) predicted in sequence test: \[0,99999\]**
Internal    2   59  -10.08  + 0 1  0.40  -6.58  -2.17  0.00  20  IRLFLSVNLLPWHSFLLQF
Internal    2   59   -8.80  + 2 2  0.40  -6.58   1.01  0.00  20  QALSLCKPAPMAFFSASI
Terminal    2   23   -5.55  + 1 0  0.40   0.00  -0.74  0.00   8  SGSFSL\*
Terminal    2  115   -6.83  + 0 0  0.40   0.00  -3.92  0.00  38  IRLFLSVNLLPWHSFLLQFSPSLTTHPATHAGNLRY
L\*
Terminal    2  144   -5.78  + 2 0  0.40   0.00  -1.30  0.00  48  QALSLCKPAPMAFFSASIQSIPDHPPSHPCWKSEIS
LTPPPSHSHS\*
Terminal    3   25   -9.22  - 2 0  0.00  -6.33  -1.04  0.00   8  LQRERA\*
Internal    7   59   -9.50  + 0 2 -0.01  -6.58  -0.11  0.00  18  ALSLCKPAPMAFFSASI
Internal    7   59  -10.55  + 1 1 -0.01  -6.58  -2.73  0.00  19  LFLSVNLLPWHSFLLQF
Terminal    7   23   -6.12  + 2 0 -0.01   0.00  -1.55  0.00   6  SFSL\*
Terminal    7  115   -7.30  + 1 0 -0.01   0.00  -4.48  0.00  37  LFLSVNLLPWHSFLLQFSPSLTTHPATHAGNLRYL\*
Terminal    7  144   -6.47  + 0 0 -0.01   0.00  -2.42  0.00  46  ALSLCKPAPMAFFSASIQSIPDHPPSHPCWKSEISL
TPPPSHSHS\*
... 

**% bin/geneid -P param/human3iso.param -xo test.fa**


2\. gff format

**gff-version 2**
** date Thu Sep 27 15:46:06 2003**
** source-version: geneid v 1.2 -- geneid@imim.es**
** Sequence test - Length = 198285 bps**
** Exons(x) predicted in sequence test: \[0,99999\]**
test    geneid\_v1.2     Internal        2       59      -10.08  +       0
test    geneid\_v1.2     Internal        2       59      -8.80   +       2
test    geneid\_v1.2     Terminal        2       23      -5.55   +       1
test    geneid\_v1.2     Terminal        2      115      -6.83   +       0
test    geneid\_v1.2     Terminal        2      144      -5.78   +       2
test    geneid\_v1.2     Terminal        3       25      -9.22   -       2
test    geneid\_v1.2     Internal        7       59      -9.50   +       0
test    geneid\_v1.2     Internal        7       59      -10.55  +       1
test    geneid\_v1.2     Terminal        7       23      -6.12   +       2
test    geneid\_v1.2     Terminal        7      115      -7.30   +       1
test    geneid\_v1.2     Terminal        7      144      -6.47   +       0
test    geneid\_v1.2     First          26       91      -7.08   -       0
test    geneid\_v1.2     First          26       40      -6.56   -       0
test    geneid\_v1.2     First          26       35      -6.35   -       0
test    geneid\_v1.2     Internal       26      140      -7.80   -       1
test    geneid\_v1.2     Internal       26       67      -8.90   -       0
test    geneid\_v1.2     First          34       59      -9.51   +       0
test    geneid\_v1.2     Single         34      144      -6.49   +       0
test    geneid\_v1.2     Terminal       52      140      -9.19   -       2
test    geneid\_v1.2     Terminal       52       67      -7.05   -       1    
...

**% bin/geneid -GP param/human3iso.param -xo test.fa**

+
  

# Multi-fasta files

geneid can process files containing more than one FASTA sequence. Moreover, external information as annotations and HSPs can be provided for every sequence. **Requirement**: records belonging to the same Locus must be sorted by first position.  

Click over every example to see the corresponding output:

*   [Multi-fasta file](./sequence/5seqs.fa)
*   [Multi-fasta annotations](./sequence/tmp.evi)
*   [Multi-fasta homology information](./sequence/tmp.hsp)



[Back to top](#top)

[Previous Chapter](https://github.com/Victorg1999/geneid/wiki/Chapter-3) · . [Next Chapter](https://github.com/Victorg1999/geneid/wiki/Chapter-5)

Enrique Blanco Garcia © 2003