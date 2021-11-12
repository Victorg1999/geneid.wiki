<td class="userspace" border="0" cellpadding="0" cellspacing="0">

**<u>Training Tutorial</u>**

<br>

<b>IMPORTANT:</b> The user interested in training <tt>geneid</tt> should have access to a unix/linux working environment and have at least basic knowledge of linux command line instructions, BASH shell scripting and the UNIX-based computer languages <a href="http://en.wikipedia.org/wiki/AWK">gawk</a> and <a href="http://en.wikipedia.org/wiki/Perl">perl</a> . <br>
Furthermore, some programs are C-based and require compilation. Instructions on how to compile should be contained within the program packages. Finally it is likely that the user will have to make gawk and perl scripts executable after downloading them. This can be done by running the following linux command: <b>chmod 755 filename.awk[pl]</b>.<br>
The user should also check that the different "shebangs" for gawk, perl and bash indicate the proper path of the different executables and are at the top of every script. For example "#!/usr/bin/perl" is known as the perl shebang. It is put at the top of a perl script, and it tells the web server (like Apache) where to find the perl executable.<br>

<font size="2" face="arial black">
</font><p><font size="2" face="arial black">&nbsp;<br class="hh">

<b>Initial set of files required for training/evaluation of <tt>geneid</tt>: </b> <br>
</font>
</p><ul>
<li> Fasta sequences containing the training set gene models: <a href="https://raw.githubusercontent.com/Victorg1999/geneid/master/Geneid_Training_Tutorial/pmarinus4training.fa">pmarinus4training.fa</a>
</li><li> Fasta sequences containing the evaluation set gene models: <a href="https://raw.githubusercontent.com/Victorg1999/geneid/master/Geneid_Training_Tutorial/pmarinus4evaluation.fa">pmarinus4evaluation.fa</a>
</li><li> Sequence  including gene models of training set in tabular format: <a href="https://raw.githubusercontent.com/Victorg1999/geneid/master/Geneid_Training_Tutorial/pmarinus4training.tbl">pmarinus4training.tbl</a>
</li><li> Sequence  including gene models of evaluation set in tabular format: <a href="https://raw.githubusercontent.com/Victorg1999/geneid/master/Geneid_Training_Tutorial/pmarinus4evaluation.tbl">pmarinus4evaluation.tbl</a>
</li><li> Annotation file corresponding to training set gene models: <a href="https://github.com/Victorg1999/geneid/blob/master/Geneid_Training_Tutorial/pmarinus4training.gff">pmarinus4training.gff</a>
</li><li> Annotation file corresponding to training set gene models: <a href="https://github.com/Victorg1999/geneid/blob/master/Geneid_Training_Tutorial/pmarinus4evaluation.gff">pmarinus4evaluation.gff</a>
</li></ul>
<br class="hh">
<b>NOTE: For <i>Perkinsus marinus</i> we used 765 sequences as part of the training set and 250 gene models to test the newly developed parameter file.</b><br class="hh">
 <br>
<p></p>

1)In the first step of training process the CDS and intronic regions (in fasta format) of the each of the annotated gene models are extracted from the fasta files given their annotation coordinates (gff file). The CDS and intonic fastas can be obtained by using the <i>in-house program</i> <a href="https://github.com/Victorg1999/geneid/blob/master/Geneid_Training_Tutorial/SSgff.tgz">SSgff (tar-gzipped version)</a>. <br><br>

The following wrapper <a href="http://en.wikipedia.org/wiki/Bash">BASH</a> script gives an example of how the CDS and intron sequences can be extracted from the genomic (<b>training</b>) fastas above: <br><br>

```diff
+ #!/bin/bash

+ mkdir -p ./intron
+ mkdir -p ./cds
+ mkdir -p ./fastas

+ cd ./fastas/

#obtain multi -fastas

+ TblToFastaFile pmarinus4training.tbl

+ while read genomic_id gene_id
+ do
+ echo $genomic_id
+ echo $gene_id
+   egrep -w "$gene_id\$" <b>pmarinus4training.gff</b> &gt;   /tmp/$$gff
+   <b>SSgff -cE</b> ../fastas/$genomic_id   /tmp/$$gff \
+      | sed -e 's/:/_/' -e 's/ CDS//' \
+    &gt; ../cds/$gene_id<br>
+   <b>SSgff -iE</b> ../fastas/$genomic_id   /tmp/$$gff \
+      | sed -e 's/:/_/' -e 's/ Intron.*//' \
+    &gt; ../intron/$gene_id
+ done &lt; locus_id_training
```
<b>NOTE:</b> "locus_id_training" contains the list of all sequences and genes (fields $1 and $9 of the gff file). In the example above the genomic sequences are placed in a directory "fastas" and we the output CDS and intron fastas are output into directories "CDS" and "Intron". <br><br>A series of 765 single or multi-fasta files will be created in each of these 2 directories which should be concatenated into single multi-fasta files. It will also be necessary to convert these files to tabular format which can be done using the following awk script: <a href="https://github.com/Victorg1999/geneid/blob/master/Geneid_Training_Tutorial/FastaToTbl">FastaToTbl</a>. Finally the CDS sequences should be converted to proteins and the user should look for any sequences with in-frame stops and remove the from the training/evaluation set. Nucleotide CDS sequences can be converted to protein sequences using the <a href="https://github.com/Victorg1999/geneid/blob/master/Geneid_Training_Tutorial/Translate">Translate</a> script (To run Translate the user will also need <a href="https://github.com/Victorg1999/geneid/blob/master/Geneid_Training_Tutorial/genetic.code">genetic.code</a>). The user will also use <a href="https://github.com/Victorg1999/geneid/blob/master/Geneid_Training_Tutorial/TblToFastaFile">TblToFastaFile</a> to convert the multi-fasta file into separate fasta files. <br class="hh"><br> 

The following wrapper <a href="http://en.wikipedia.org/wiki/Bash">BASH</a> script lists the steps described above:<br class="hh">
<br>
<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

# Convert fasta files to tabular fasta

<b>FastaToTbl</b> all.cds.fa &gt; all.cds.tbl

<b>FastaToTbl</b> all.intron.fa &gt; all.intron.tbl

# Translate the CDS
mkdir./protein ; cd ./protein;

<b>FastaToTbl</b> ./cds/* | <b>Translate</b> | <b>TblToFastaFile</b>

# Checking for stop codons in the coding region

<b>FastaToTbl</b>./protein/* | grep "[A-Z]\*[A-Z]" |\
 gawk '{print $1}' | uniq
<br><br></pre>
</font>


In a second step start and stop codons and all splice sites of each of the annotated genes given the fasta files and gff coordinates again using <a href="./docs/training/software/SSgff.tgz">SSgff (tar-gzipped version)</a>.

The following wrapper <a href="http://en.wikipedia.org/wiki/Bash">BASH</a> script gives an example of how the splice sites and start/stop codons can be extracted from the genomic (<b>training</b>) fastas above: <br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

mkdir -p ./sites

while read genomic_id gene_id
do
   echo $genomic_id
   echo $gene_id
   egrep -w $gene_id <b>pmarinus4training.gff</b> &gt; /tmp/$$gff
  <b>SSgff -dabeE</b> ../fastas/$genomic_id /tmp/$$gff \
      &gt; /tmp/$$all_sites

  for site in Acceptor Donor Stop Start
  do
    echo $site
    grep -A 1 $site /tmp/$$all_sites | sed '/--/d' \
    &gt;&gt; ../sites/${site}_sites
 
    done
done &lt; locus_id_training<br><br></pre>
</font>

<b>NOTE:</b> "locus_id_training" contains the list of all sequences and genes (fields $1 and $9 of the gff file). In the example above the genomic sequences are placed in a directory "fastas" and we the output CDS and intron fastas are output into directories "sites". Four multi-fasta files will be created for each type of site (<i>i.e.</i> "Donor_sites"). <br class="hh"><br> These files should be converted to tabular format as described above using <a href="./docs/training/software/FastaToTbl">FastaToTbl</a>.<br class="hh">

It is also suggested that the user filter out those splice sites and start codons that are not canonical from the training set. This can be done by employing the following BASH script (example for Donor sites):<br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

#####Donors

gawk '{print $2}' ./Donor_sites.tbl |\
 egrep -v '^[atcgNATCGn]{31}GT' &gt; seqs_Don
<b>#11 out of 4277 non-standard donors</b>

egrep -f seqs_Don Donor_sites.tbl | gawk '{print $1}' - \
| sort | uniq &gt;  seqs_wrong_Don

egrep -vf seqs_wrong_Don Donor_sites.tbl &gt; Donor_sites_filter1.tbl
<b>#4266 canonical donor sites</b>
<br><br></pre>
</font>

In the following step of the training process the user will derive frequency matrices for the donors, acceptors and start codons.<br>
However to do this the user will first have to parse the sequences (normally the sequences in which the gene models are embedded) for background dinucleotides ("GT","AG" or "ATG") flanked by approximately 30 nucleotides of sequence on each side. The awk program <a href="./docs/training/software/FindRegexp">"FindRegexp"</a> and the BASH script <a href="./docs/training/software/BoundarySites.sh">"BoundarySites.sh"</a> can be used to obtain these background sequences in an appropriate format. Furthermore in order to exclude the real donors, acceptors and starts from the background the user can use a combination of awk and linux commands (as shown below).  It should be pointed out that this program can be very slow if we are dealing with large fasta files. <br><br>

The following BASH script demonstrates how the user can obtain the background data for "GT", "AG" and "ATG":
<br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

<b>############# Obtaining all the GT sites</b>

FindRegexp GT &lt; pmarinus4training.tbl \
 | join pmarinus4training.tbl - | BoundarySites.sh -2 31 \
 | gawk '{for (i=2;i&lt;=NF;i+=2) print $1"_"$i,$(i+1)}' | sort \
 &gt; all.GTs
#981,326

<b># Obtaining the false donor sites</b>

gawk '{print $1"_"$5+1}' pmarinus4training.gff | sort \
   |  join -v 1 all.GTs -  \
   &gt; all.false_GTs.tbl
#979,004

<b>#############  Obtaining all the AG sites</b>

FindRegexp AG &lt; pmarinus4training.tbl\
 | join pmarinus4training.tbl  - | BoundarySites.sh +4 28 \
 | gawk '{for (i=2;i&lt;=NF;i+=2) print $1"_"$i,$(i+1)}' | sort \
 &gt; all.AGs
#1,089,374

<b># Obtaining the false acceptor sites</b>

gawk '{print $1"_"$4-2}'  pmarinus4training.gff | sort \
   |  join -v 1 all.AGs -  \
   &gt; all.false_AGs.tbl
#1,087,071

<b>############# Obtaining all the ATG sites </b>
FindRegexp ATG &lt; pmarinus4training.tbl \
 | join  pmarinus4training.tbl  - | BoundarySites.sh +2 30 \
 | gawk '{for (i=2;i&lt;=NF;i+=2) print $1"_"$i,$(i+1)}' | sort \
 &gt; all.ATGs
#304,920


<b># Obtaining the false Start sites</b>

gawk '{print $1"_"$4}' pmarinus4training.gff | sort \
   |  join -v 1 all.ATGs -  \
   &gt; all.false_ATGs.tbl
#304,456
</pre>
</font><br><br>


If the user goes through the training protocol described in the BASH scripts of the previous section she should now have the following files required in subsequent steps: <br class="hh">

<font size="2" face="arial black">
</font><p><font size="2" face="arial black">&nbsp;<br class="hh">
<b> Set of files required in subsequent <tt>geneid</tt> training steps: </b> <br>
</font>
</p><ul>
<li> Multi-fasta of training CDS sequences: <a href="./docs/training/output/all.cds.fa">all.cds.fa</a>
</li><li> CDS sequences in tabular format: <a href="./docs/training/output/all.cds_filter1.tbl">all.cds.tbl</a>
</li><li> Multi-fasta of training intronic sequences: <a href="./docs/training/output/all.intron.fa">all.intron.fa</a>
</li><li> Intronic sequences in tabular format: <a href="./docs/training/output/all.intron.tbl">all.intron.tbl</a>
</li><li> Donor Sites in tabular format: <a href="./docs/training/output/Donor_sites_filter1.tbl">Donor_sites_filter1.tbl</a>
</li><li> Acceptor sites in tabular format: <a href="./docs/training/output/Acceptor_sites_filter1.tbl">Acceptor_sites_filter1.tbl</a>
</li><li> Start codons in tabular format: <a href="./docs/training/output/Start_sites_complete_filter1.tbl">Start_sites_complete_filter1.tbl</a>
</li><li> Background "false" GT sites in tabular format: <a href="./docs/training/output/all.false_GTs.tbl.gz">all.false_GTs.tbl.gz (gzip compressed)</a>
</li><li> Background "false" AG sites in tabular format: <a href="./docs/training/output/all.false_AGs.tbl.gz">all.false_AGs.tbl.gz (gzip compressed) </a>
</li><li> Background "false" ATG sites in tabular format: <a href="./docs/training/output/all.false_ATGs.tbl.gz">/all.false_ATGs.tbl.gz (gzip compressed)</a>
</li></ul>
<br><br>

The files above should be all the user needs can to compute the markov models or PWMs for the splice sites and for deriving a model for coding DNA.<br><br>


Once the user has obtained a large set of background ATG, GT and AGs ("false" start codon and splice sites) and extracted the real splice sites and start codon profiles from the annotated sequences as described in the previous section she can proceed to calculate the frequencies of nucleotides at the positions surrounding the different sites (false and real) by using the awk script <a href="./docs/training/software/frequency.awk">frequency.awk</a>.<br> 
Then the user should determine the range around the sites which is informative (<i>i.e</i> the positional frequency of nucleotides flanking the sites is significantly different from the same positional frequencies in "false" background sites) by running another awk script: <a href="./docs/training/software/information.awk">information.awk</a>. This will give the user an indication of the range of nucleotides around the splice sites and start codon which are usefule to use in building the position weight matrices (PWMs). <br>

Furthermore the information content within the real splice sites and start codon profiles can be displayed as a graph (using the <a href="./docs/training/software/pictogram.tar.gz">pictogram (tar-gzipped version)</a> tool), in which the nucleotide height at any given position is proportional to the frequency of the base at that position with the information content being displayed as bit scores.  The following example shows the <a href="./docs/training/html/donor.html">Donor site profile</a> diagram the user would obtain for <i>P. marinus</i>. This example shows that the Donor profile includes nucleotides carrying significant information from positions -2 to +3 (with reference to the GT dinucleotide). <br><br>

Having calculated the frequencies of all real and background sites the user can proceed to obtain PWMs for the splice sites and start codon. PWMs are calculated as log-likelihood ratios of the probability of observing a nucleotide at a given position in a real site over the probability of observing the same nucleotide at the same position in a "false" site (as described in more detail elsewhere). PWMs are computed using the awk script <a href="./docs/training/software/aux4.awk">aux4.awk</a>.  Furthermore, using another awk script (<a href="./docs/training/software/files.awk">files.awk</a>) the user can restrict the PWM to the range of nucleotides found to be informative (see above) and save it in a format that can be directly introduced into the newly developed <tt>geneid</tt> parameter file for this species.<br><br>


The following BASH script exemplifies what has been described in the above paragraphs on how to compute a PWM for a donor site. PWMs for acceptor sites and start codons were obtained in a similar way.<br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

############ Computing frequencies and the amount of information

<b>#### background GTs</b>

frequency.awk 1 all.false_GTs.tbl &gt; freq.GTs.1

<b>#### real donor sites</b>

frequency.awk 1 Donor_sites_filter2.tbl &gt; freq.donors.1

<b>#### checking for significant positions to be subsequently used in PWM</b>

information.awk freq.GTs.1 freq.donors.1 | gawk 'NF==2' | more

<i>#positions 30-36 seem to be the most useful (informative) to build the PWM</i>

<b>#### Plot graph showing the the proportion of nucleotides around the donor site</b>

gawk '{print  substr($2,25,15)}' Donor_sites_filter2.tbl &gt; Donor_sites.sub
pictogram Donor_sites.sub  Donor -bits -land

<b>#### COMPUTE THE PWM for the DONOR SITE</b>

gawk -f aux4.awk freq.GTs.1 freq.donors.1 &gt; log_mat.donors

files.awk <b>30 36</b> log_mat.donors &gt; donor.geneid
</pre>
</font><br><br>

If the user follows the the steps above and calculates PWMs for each of the two splice sites and start codon she will generate the following files that can be introduced directly into the newly developed parameter file:<br><br>

<font size="2" face="arial black">
</font><p><font size="2" face="arial black">&nbsp;<br class="hh">
<b>PWMs for start codon and splice sites that should be incorporated into parameter file: </b> <br>
</font>
</p><ul>
<li> PWM for donor site in <tt>geneid</tt> format : <a href="./docs/training/parameter/donor.geneid">donor.geneid</a>
</li><li> PWM for acceptor site in <tt>geneid</tt> format: <a href="./docs/training/parameter/acceptor.geneid">acceptor.geneid</a>
</li><li> PWM for start codon in <tt>geneid</tt> format: <a href="./docs/training/parameter/starts.geneid">starts.geneid</a>
</li></ul>
<br><br>

Once the user has computed PWMs for all splice sites and start codon she can proceed to derive a model for the coding potential.  The model for coding DNA will be a Markov of order 4 or 5 depending on the <a href="./docs/training/html/gif.html">amount</a> of coding/non-coding data available. In order to estimate the number of coding and non-coding nucleotides de user can run the following BASH script:  <br><br>

<font size="2" face="Verdana" color="blue"><pre>
#!/bin/bash

gawk '{ l=length($2); L+=l; print l} END{ print "TOTAL: "L;}' all.cds.tbl
<b>#800,322  (markov5)</b>

gawk '{ l=length($2); L+=l; print l} END{ print "TOTAL: "L;}' all.intron.tbl
<b>#364,591  (markov5)</b>
</pre>
</font><br><br>

For this species we were provided with enough data to compute a more accurate Markov model of order 5 which was estimated on both exonic (<a href="./docs/training/output/all.cds_filter1.tbl">all.cds.tbl</a>) and intronic (<a href="./docs/training/output/all.intron.tbl">all.intron.tbl</a>) sequences. For the exon sequences we estimate the transition probability distribution of each nucleotide given the pentanucleotide preceding it for each of the three possible frames and an initial probability matrix from the pentamers observed at each codon position using the awk program <a href="./docs/training/software/MarkovMatrices.awk">MarkovMatrices.awk</a>. For the intron sequences a single transition matrix was computed as well as a single initial probabilty matrix using the awk script <a href="./docs/training/software/MarkovMatrices-noframe.awk">MarkovMatrices-noframe.awk</a>. Once the Initial and Transition probability matrices are calculated the user proceed to compute the coding potential. The coding potential is computed as log-likelihood ratio (as described in more detail elsewhere) using the the awk programs <a href="./docs/training/software/pro2log_ini.awk">pro2log_ini.awk</a> (ratios of Initial probability matrices between exonic and intronic sequences) and <a href="./docs/training/software/pro2log_tran.awk">pro2log_tran.awk</a> (ratios of Transition probability matrices between exonic and intronic sequences). The user should also open the actual programs to check for running options. <br><br>


The following BASH script employs a combination of the scripts indicated above, awk and linux commands that will allow the user to compute the coding potential in format which can be introduced into the <tt>geneid</tt> parameter file for this species.<br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

##########################
# Building coding statistic (Markov model order 5)
#Generating the initial and transition matrices
# without stop codon
#################
#markov5
##################

gawk '{print $1,substr($2,1,length($2)-3)}' all.cds_filter1.tbl | gawk -f MarkovMatrices.awk <b>5</b> set1.cds

sort +1 -2  -o <b>set1.cds.5.initial set1.cds.5.initial</b>
sort +1 -2  -o <b>set1.cds.5.transition set1.cds.5.transition</b>

gawk -f MarkovMatrices-noframe.awk <b>5</b>  set1.intron all.intron_filter1.tbl

sort -o <b>set1.intron.5.initial set1.intron.5.initial</b>
sort -o <b> set1.intron.5.transition set1.intron.5.transition</b>


<b>##  Compute log-likelihood exon matrices, assuming intron</b>
<b>##  matrices describing background probabilities</b>

gawk -f pro2log_ini.awk <b>set1.intron.5.initial set1.cds.5.initial</b> \
  &gt;  set1.cds-intron.5.initial
gawk -f pro2log_tran.awk <b>set1.intron.5.transition set1.cds.5.transition</b> \
  &gt;  set1.cds-intron.5.transition

gawk 'BEGIN {p=-1}{if (((NR+2) % 3)==0) p+=1; print $2,p,$1,$3}' \
  set1.cds-intron.5.initial &gt; <b>set1.cds-intron.5.initial.geneid</b>
gawk 'BEGIN {p=-1}{if (((NR+2) % 3)==0) p+=1; print $2,p,$1,$4}' \
  set1.cds-intron.5.transition &gt; <b>set1.cds-intron.5.transition.geneid</b>
</pre>
</font><br><br>

If the user goes through the training protocol described above of she should up with two coding potential probability matrix files which are ready to be inserted into the parameter file for this species: <br class="hh">

<font size="2" face="arial black">
</font><p><font size="2" face="arial black">&nbsp;<br class="hh">
<b>PWMs for start codon and splice sites that should be incorporated into parameter file: </b> <br>
</font>
</p><ul>
<li>  coding potential probability distribution ratio (Initial) in <tt>geneid</tt> format: <a href="./docs/training/parameter/set1.cds-intron.5.initial.geneid">set1.cds-intron.5.initial.geneid</a>
</li><li>  coding potential probability distribution ratio (Transition) in <tt>geneid</tt> format: <a href="./docs/training/parameter/set1.cds-intron.5.transition.geneid">set1.cds-intron.5.transition.geneid</a>
</li></ul>
<br><br>


At this stage the user can start building an initial (un-optimized) version of the parameter file for <i>Perkinsus marinus</i> using the previously computed PWMs and the coding potential data. The user can obtain a "template" of a  <tt>geneid</tt> parameter file <a href="./docs/training/parameter/geneid_template.param">here</a>. <br><br>

At this point the user can start introducing the start codon and splice site profiles into the appropriate places in the template file. It should be noted that at present the syntax has to be strictly followed. <br><br> The start site profile (<a href="./docs/training/parameter/starts.geneid">starts.geneid</a>) should be inserted after the comment <b>"# These are the start transition probabilities"</b>. Furthermore each of the profiles has four parameters that should be considered when inserting them; for example for the start profile <br><br>

# Parameters to Predict Sites: Lenght, Offset, Cutoff and order (Markov chain)<br>
Start_profile<br>
<b>13 8 -5 0</b><br><br>

"10" corresponds to the length of the profile.<br>
"5"  corresponds to the offset position. <br>
"-5" is the score cutoff threshold meaning that scores below this value are not considered. <br>
"0" is the order. If the user had computed a Markov chain or order 1 or 2 to model the splice sites she would place a "1" or "2" in this position. For PWMs the order is always "0".<br><br>

<b>NOTE:</b> In geneid the offset is calculated in relation to the exon (not intron). This can be more easily explained by looking at the following examples of each one of the profiles:<br><br>

<font size="2" face="Verdana" color="blue"><pre>
<b>HOW TO CALCULATE THE OFFSET FOR THE DIFFERENT SITES:</b> 

<b>#start profile:</b>

1  2  3  4  5  6 <b> 7 8 9</b> 10 11 12 13
C  T  A  C  A  G <b> A T G</b> A  T  A  G

In the example above the hypothetical start profile has 13 positions, the exon starts at position 7 (ATG) and the previous intron ends at position 6. 
Therefore the offset in this example would be "6" (before first position of exon).

<b>#donor profile:</b>

1  2  3  4  5  6 <b> 7 8</b> 9  10 11
A  G  C  G  T  G <b> G T</b> A  G  C

In the example above the hypothetical donor profile has 11 positions, the intron starts at position 7 (GT) and the exon ends at position 6. 
Therefore the offset in this example would be "5" (before last position of exon).

<b>#acceptor profile:</b>


1  2  3  4  5  6 <b> 7 8</b> 9  10 11 12
C  T  A  C  A  G <b> A G</b> A  T  A  G

In the example above the hypothetical acceptor profile has 12 positions, the exon starts at position 9 (AG) and the intron ends at position 8. 
Therefore the offset in this example would be "8" (before first position of exon)

Following the rules above, the different sites profile parameters for <i>Perkinsus marinus</i> should be: 

# Parameters to Predict Sites: <b> Lenght, Offset, Cutoff and order (Markov chain)</b>
Start_profile
13 8 -5 0
# These are the start transition probabilities


Acceptor_profile
15 13 -5 0
# These are the acceptor transition probabilities


Donor_Profile
7 1 -5 0
# These are the donor transition probabilities
</pre>
</font><br><br>


Once the user has inserted the different PWM profiles following the instructions shown above she can proceed to insert the markov chain matrices intot the appropriate places in the parameter file. But first the user must indicate the Markov order number below "Markov_oligo_logs_file" in the parameter file (in this case "5" for a Markov model of this order). The user should then insert the Markov Initial and Transition probability matrices (<a href="./docs/training/parameter/set1.cds-intron.5.initial.geneid">set1.cds-intron.5.initial.geneid</a> and <a href="./docs/training/parameter/set1.cds-intron.5.transition.geneid">set1.cds-intron.5.transition.geneid</a>) below the text "Markov_Initial_probability_matrix" and "Markov_Transition_probability_matrix" respectively. <br><br> 

<font size="2" face="Verdana" color="blue"><pre>
# Parameters to Predict Exons: Markov chains(initial - transition)
Markov_oligo_logs_file
<b>5</b>

Markov_Initial_probability_matrix


Markov_Transition_probability_matrix
</pre>
</font><br><br>

The parameter file has another section at its very end ("Gene model") which when optimized can improve the gene prediction by increasing the stringency of the gene assemblies.For example for  <i>Perkinsus marinus</i> when know from information extracted from the training set that 99% of 5076 introns range between 21 and 1600. Therefore the user can force <tt>geneid</tt> to only assemble genes within these limits by setting low and high boundaries for intron length below "INTRAgenic connections" that are similar to the range of values observed in the training set. It could also prove useful to set a minimum (and maximum) intergenic distance (below "INTERgeneic connections") especially in gene-dense organisms.<br> 
The values the user can insert for this species are shown below (in bold): <br><br> 

<font size="2" face="Verdana" color="blue"><pre>
# Global Parameters
# GENE MODEL: Rules about gene assembling (GenAmic)
General_Gene_Model
<b># INTRAgenic connections</b>
<b>First+:Internal+                Internal+:Terminal+             15:2000 block</b>
<b>Terminal-:Internal-             First-:Internal-                15:2000 blockr</b>
# External features
Promoter+                       First+:Single+                  50:4000
Terminal+:Single+               aataaa+                         50:4000
First-:Single-                  Promoter-                       50:4000
aataaa-                         Single-:Terminal-               50:4000
<b># INTERgeneic connections</b>
<b>aataaa+:Terminal+:Single+       Single+:First+:Promoter+        150:Infinity</b>
<b>aataaa+:Terminal+:Single+       Single-:Terminal-:aataaa-       150:Infinity</b>
<b>Promoter-:First-:Single-        Single+:First+:Promoter+        150:Infinity</b>
<b>Promoter-:First-:Single-        Single-:Terminal-:aataaa-       150:Infinity</b>
# BEGINNING and END of prediction
Begin+                          First+:Internal+:Terminal+:Single+ 0:Infinity
Begin-                          First-:Internal-:Terminal-:Single- 0:Infinity
First+:Internal+:Terminal+:Single+               End+              0:Infinity
First-:Internal-:Terminal-:Single-               End-              0:Infinity
</pre>
</font><br><br>

At this point the user will have a working <i>Perkinsus marinus</i> parameter file albeit not yet optimized. There are two parameters internal to the parameter file of geneid (elaborated in more detail elsewhere) which can be modified to optimize gene predictions. These parameters (shown <a href="./docs/training/html/optimization.html">here</a>) basically set cutoffs to the the scores of the predicted exons to minimize overprediction (eWF) and set the ratio of information from signal and coding statistics used (oWF).A more detailed explanation can be found elsewhere in our group's page. <br><br>
"Optimization" basically consists of evaluating the <tt>geneid</tt> predictions on the training set against the training set annotations themselves and picking the combination of oWF and eWF that optimize the prediction accuracy as measured by accuracy at nucleotide, exon and gene level. Very briefly, "evaluate" gives the user a measure of the "sensitivity" or the proportion of annotated nucleotides, exons or genes that are predicted correctly and the "specificity" or the proportion of the predicted nucleotides/exons/genes which are true-positive (<i>i.e.</i>) fall within the annotations; a more detailed explanation can be found elsewhere). The evaluation tool we use to can be downloaded from <a href="./docs/training/software/Evaluation.tgz">here (tar-gzipped version)</a>.<br><br>
"Optimization" requires some processing of the input files using a combination of linux and awk command line instructions as well as the awk tool <a href="./docs/training/software/gff2cds">gff2cds</a>. The steps involved in setting up the optimization process are shown in the BASH script below:<br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

<b>###obtain list of training set fastas containing annotated genes with their respective length</b> 

gawk '{print $1,length($2)}' pmarinus4training.tbl | sort | uniq \
 &gt; cds_tmp4training

<b>###convert gff-format gene annotations into "cds" format using gff2cds tool</b>

<b>gff2cds</b> source="P.marinus" pmarinus4training.gff \
| sort | join  cds_tmp4training - &gt; <b>pmarinus4training.cds</b>

<b>### set up gff file for compatibility with evaluation tool</b>

gawk 'BEGIN{while (getline&lt; ARGV[1]&gt;0){len[$1]=$2;};ARGV[1]="";OFS="\t";} \
  {if (NR==1) {ant=$1;print $1,$2,"Sequence",1,len[ant],".",".",".","."};  \
   if ($1!=ant) {print "#$";ant=$1;print $1,$2,"Sequence",1,len[ant],".",".",\
   ".","."}; print }' <b>pmarinus4training.cds</b> <b>pmarinus4training.gff</b> &gt; <b>pmarinus4training.eval.gff</b>
</pre>
</font><br><br>

If the user follows the setup steps shown above she should end up with the following file: <a href="./docs/training/output/pmarinus4training.eval.gff">pmarinus4training.eval.gff</a>, which will be necessary in the optimization process.<br><br>
The optimization process itself requires an AWK BASH-embedded script. This script (<a href="./docs/training/software/Optimization_new.sh">Optimization_new.sh</a>) basically allows the user to go through an user-selected range of oWF and eWF. <tt>Geneid</tt> is run and the resulting predictions evaluated for each combination of oWF and eWF (against the training set annotations). Before running this script the user should edit the "Optimization_new.sh" file to make sure that the $PATH of both <tt>geneid</tt> ($GENEID) and the evaluation ($EVAL) program are correctly indicated (in bold):<br><br>   

<font size="2" face="Verdana" color="blue"><pre>
<b>#section of Optimization_new.sh:</b>
.
.
.
while [ $of -ne 0 ]
do
        IeWF=$IeWFini
        ef=`gawk "BEGIN{print ($IeWF &lt;= $FeWF) ? 1 : 0}"`

      while [ $ef -ne 0 ]
      do

              # update exon score in geneid.param.multi

             gawk "{if (NR==27)  {print 1-$IoWF+0.2, 1-$IoWF-0.1, 1-$IoWF-0.1, 1-$IoWF+0.2;} else if (NR==30)  {print $IoWF, $IoWF, $IoWF, $IoWF;} \
             else if (NR==36) {print $IeWF, $IeWF, $IeWF, $IeWF;} else  print}" $PARAM &gt; /tmp/tmp.$$

              # make gene predictions $BIN/geneid/bin/geneid

      <b>   $GENEID/geneid -GP</b> /tmp/tmp.$$ $SEQFILE | gawk 'NR&gt;5 {if ($2=="Sequence") print "#$"; if (substr($1,1,1)!="#") print }' - | egrep -v 'exon' - &gt; /tmp/Predictions.$$.gff

              # evaluate gene predictions

      <b>   $EVAL/evaluation -sta</b> /tmp/Predictions.$$.gff $CDSFILE | tail -2 | head -1 | \
gawk "{printf \"%6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f %6.2f\\n\", $IoWF, $IeWF, \$1, \$2, \$3, \$4, \$5, \$6, \$7, \$8, \$12, \$13}"

              ## remove files

              rm /tmp/Predictions.$$.gff

          IeWF=`echo $IeWF $deWF | gawk '{print $1+$2}'`
          ef=`gawk "BEGIN{print ($IeWF &lt;= $FeWF) ? 1 : 0}"`
        done

    IoWF=`echo $IoWF $doWF | gawk '{print $1+$2}'`
    of=`gawk "BEGIN{print ($IoWF &lt;= $FoWF) ? 1 : 0}"`
  done
.
.
.
</pre>
</font><br><br>

The optimization script requires as input the newly built <i>Perkinsus marinus</i> parameter file (<a href="./docs/training/parameter/Pmarinus.param.gz">Pmarinus.param.gz (gzipped)</a>), the multi-fasta sequence containing the annotations (<a href="./docs/training/sequence/pmarinus4training.fa">pmarinus4training.fa</a>) and the evaluation tool-compatible gff annotations contained in the fastas (properly sorted to match the order of the sequences in the fasta file): <a href="./docs/training/output/pmarinus4training.eval.gff">pmarinus4training.eval.gff</a>. The actual command line instruction and output is as follows: (the accuracy performance was sorted so that the bottom values should indicate oWF/ eWF values which optimize performance). It should be mentioned that this optimization process can be quite slow when dealing with large fastas as is the case here.<br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

Optimization_new.sh <b>Pmarinus.param pmarinus4training.fa</b> <b>pmarinus4training.eval.gff</b> &gt; <b>pmarinus4training.param.optimization </b>

###sorting of accuracy performance 

sort +4n -5 +7n -8 +8nr -9 <b>pmarinus4training.param.optimization</b>

  <b>oWF    eWF</b>        SN     SP      CC    SNe    SPe    SNSP    raME   raWE   raMG    raWG
  0.40  -3.00       0.95   0.12   0.26   0.77   0.10   0.44    0.07   0.87   0.00   0.87
  0.40  -2.50       0.96   0.12   0.26   0.79   0.09   0.44    0.05   0.89   0.00   0.88
  0.30  -2.50       0.96   0.12   0.26   0.78   0.09   0.44    0.04   0.89   0.00   0.87
  0.35  -2.50       0.96   0.12   0.26   0.79   0.09   0.44    0.04   0.88   0.00   0.88
 <b> 0.35  -3.00       0.95   0.12   0.27   0.77   0.10   0.44    0.07   0.87   0.00   0.86</b>


<b>oWF</b>  = exon factor
<b>eWF</b>  = exon weight
SN  = sensitivity nucleotide level
SP  = specificity nucleotide level
CC  = correlation SN/SP
SNe  = sensitivity exon level
SPe  = specificity exon level
SNSP  = correlation SNe/Spe
raME  = ratio missing exons
raWE  = ratio wrong exons
raMG  = ratio missing genes
raWG  = ratio wrong genes
</pre>
</font><br><br>

<b>NOTE:</b> From the output of the "Optimization_new.sh" it will be obvious to the user that all accuracy estimates related to specificity are very low. The explanation for this is that the fasta files correponding to <i>Perkinsus marinus</i> sequences are not fully annotated and therefore <tt>geneid</tt> is predicting potentially real genes in regions that remain annotated hence lowering the specificity of the predictions. Regardless based on this optimization we select the combination of oWF/ eWF values that seem to maximize performance. These values ( 0.35  and -3.00 respectively)  are then inserted into the parameter file.<br><br>

In a final step of the training process the fully optimized parameter file (<a href="./docs/training/parameter/pmarinus_geneid.param.gz">pmarinus_geneid.param (gzip compressed)</a>) is used to predict sequences on the evaluation (test) set fastas (<a href="./docs/training/sequence/pmarinus4evaluation.fa">pmarinus4evaluation.fa</a>). However, in order to minimize the low specificity caused by the lack of a complete annotation of the multi-fasta sequence, prior to evaluation we extract the annotations with 500 nt of flanking sequence from the original fasta file. In order to do so the the use must run the awk script <a href="./docs/training/software/gff2gp.awk">gff2gp.awk</a> (setting the value of the line "context=" to 500) using <a href="./docs/training/sequence/pmarinus4evaluation.gff">pmarinus4evaluation.gff</a> as the input file. The command line that should be used to obtain a golden path (gp)-compliant file is:<br><br>
 
<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

<b>gff2gp.awk</b> pmarinus4evaluation.gff | sort &gt; <b>pmarinus4evaluation.gp</b> 
</pre>
</font><br><br>

The user can then use the output of "gff2gp.awk", <a href="./docs/training/sequence/pmarinus4evaluation.gp">pmarinus4evaluation.gp</a> as the input of the perl script <a href="./docs/training/software/getgenes.pl">getgenes.pl</a> that can be used to both obtain a new set of fasta files with the number of flanking nucleotides previously selected (<i>i.e.</i> 500), and to convert "pmarinus4evaluation.gp" file to gff format. It should be noted that "getgenes.pl" requires that another program (<a href="./docs/training/software/chromosomechunk">chromosomechunk</a> ) be in the same directory as the input file (<a href="./docs/training/sequence/pmarinus4evaluation.gp">pmarinus4evaluation.gp</a>). It is also necessary that the user convert the multi-fasta <a href="./docs/training/sequence/pmarinus4evaluation.tbl">pmarinus4evaluation.tbl</a> into 250 separate fastas using the awk script <a href="./docs/training/software/TblToFastaFile">TblToFastaFile</a>, and place them into a separate directory (<i>i.e.</i> ./fastas4evaluation/). Finally "getgenes.pl" outputs the sequences in tabular format that can be converted to fasta with <a href="./docs/training/software/TblToFasta">TblToFasta</a>. <br> 

The following wrapper <a href="http://en.wikipedia.org/wiki/Bash">BASH</a> script lists the steps described above:<br class="hh">
<br>
<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

<b>## Convert the gff to gp (golden path)</b>
<b>## 500 flanking nucleotidesk</b>

<b>gff2gp.awk</b> pmarinus4evaluation.gff | sort &gt; <b>pmarinus4evaluation.gp</b>

<b>##fix to ensure that getgenes.pl does not crash when flanking sequence extends past end of sequence</b>

gawk '{print $1,$9}' pmarinus4evaluation.gff | sort | uniq &gt; locus_id_evaluation

gawk '{print $1,length($2)}' pmarinus4evaluation.tbl | sort &gt; all_fastas_length

<b>join</b> all_fastas_length locus_id_evaluation | gawk '{print $3,$1,$2}'  &gt; <b>evaluation_contigs_length</b>

<b>join</b> evaluation_contigs_length pmarinus4evaluation.gp &gt; pmarinus4evaluation_mod.gp

gawk 'BEGIN{OFS=" ";FS=" ";}{if ($3&lt;=$7){coord=1;tot=split($12,array,",");array[tot-1]=$3;s="";\
for(coord=1;coord&lt;=tot-1;coord++){s=s""array[coord]","};print $1,$2,$5,$6,$3,$8,$9,$10,$11,s;}else{print $1,$2,$5,$6,$7,$8,$9,$10,$11,$12 }}' \
<b> pmarinus4evaluation_mod.gp</b>  &gt; <b> pmarinus4evaluation.gp</b>

<b>### extract fastas from multi-fasta file and place them in a directory</b>
-
mkdir -p ./fastas4evaluation/; cd ./fastas4evaluation/

<b>TblToFastaFile</b> ../pmarinus4evaluation.tbl 

<b>cd ..</b>

<b>###extract sequence fastas + flanking sequence (make sure "chromosomechunk" is in the pmarinus4evaluation.gp directory)</b>

<b>getgenes.pl</b> ./fastas4evaluation/  pmarinus4evaluation.gp | \
 gawk 'BEGIN{b="x"}{if ($1!=b){printf "\n%s ",$1}printf "%s",$6;b=$1}END{printf "\n"}' \
| sort | sed '/^$/d' - | gawk '{print $1, toupper($2)}' - &gt;  <b>pmarinus4evaluation.gp.tbl</b>

<b>TblToFasta</b> pmarinus4evaluation.gp.tbl &gt; <b>pmarinus4evaluation.gp.fa</b> 

mkdir -p ./fastas_gp4evaluation; cd ./fastas_gp4evaluation;

<b>TblToFastaFile</b> pmarinus4evaluation.gp.tbl

<b>cd ..</b>

<b>###obtain gff annotation corresponding to extracted fastas</b> 

<b>getgenes.pl</b> ./fastas4evaluation/  pmarinus4evaluation.gp | \
gawk 'BEGIN{OFS="\t";pos=1;b="x"}{if ($1!=b){pos=1}; print $1,"P.marinus",$3,pos,pos+$5-1,".","+",".",$1$2; pos+=$5;b=$1 }' \
| egrep -v "(Intron|Utr)" -  &gt; <b>pmarinus4evaluation.gp.gff</b>
<br><br></pre>
</font>

Once the user has obtained the gff (<a href="./docs/training/sequence/pmarinus4evaluation.gp.gff">pmarinus4evaluation.gp.gff</a>) and fasta (<a href="./docs/training/sequence/pmarinus4evaluation.gp.fa">pmarinus4evaluation.gp.fa</a>) output files she should proceed to set up the gff file for evaluation (<a href="./docs/training/sequence/pmarinus4evaluation.gp.eval.gff">pmarinus4evaluation.gp.eval.gff</a>; shown below and in the "optimization" section above), and then evaluate the accuracy of the <tt>geneid</tt> predictions on the test sequences using the newly developed and optimized parameter file (<a href="./docs/training/parameter/Pmarinus.param.gz">Pmarinus.param.gz (gzipped)</a>) and the evaluation tool (<a href="./docs/training/software/Evaluation.tgz">Evaluation.tgz (tar-gzipped version)</a>). Setting up the gff for the evaluation process requires some processing of the input files using a combination of linux and awk command line instructions as well as the awk script <a href="./docs/training/software/gff2cds">gff2cds</a>. The command line instructions necessary in setting up and running the evaluation process are shown in the BASH script below: <br><br>

<font size="2" face="Verdana" color="blue"><pre>#!/bin/bash

<b>###obtain list of training set fastas containing annotated genes with their respective length</b> 

gawk '{print $1,length($2)}' pmarinus4evaluation.gp.tbl | sort | uniq \
 &gt; cds_tmp_gp4evaluation

<b>###convert gff-format gene annotations into "cds" format using gff2cds tool</b>

<b>gff2cds</b> source="P.marinus" pmarinus4evaluation.gp.gff \
| sort | join cds_tmp_gp4evaluation  - &gt; <b>pmarinus4evaluation.gp.cds</b>

<b>### set up gff file for compatibility with evaluation tool</b>

gawk 'BEGIN{while (getline&lt; ARGV[1]&gt;0){len[$1]=$2;};ARGV[1]="";OFS="\t";} \
  {if (NR==1) {ant=$1;print $1,$2,"Sequence",1,len[ant],".",".",".","."};  \
   if ($1!=ant) {print "#$";ant=$1;print $1,$2,"Sequence",1,len[ant],".",".",\
   ".","."}; print }' <b>pmarinus4evaluation.gp.cds</b> <b>pmarinus4evaluation.gp.gff</b> &gt; <b>pmarinus4evaluation.gp.eval.gff</b>

<b>##run geneid on the 250 test fastas and evaluate based on previous optimization on the training set (oWF=0.35 eWF=-3.00)</b>

<b><tt>geneid</tt> -vGP</b> <b>Pmarinus.param</b> <b>pmarinus4evaluation.gp.fa</b>  \
 |  gawk 'NR&gt;5 {OFS="\t";if ($3=="Gene") print "#$"; $2="geneid_Pmarinus"; \
      if (substr($1,1,1)!="#") print }' - | egrep -v 'exon' - \
    &gt;<b> pmarinus.geneid.eval.gff</b>


<b>evaluation -sta</b> <b>pmarinus.geneid.eval.gff</b> <b>pmarinus4evaluation.gp.eval.gff</b> | gawk '{OFS="  &amp;  ";$1=$1;print}' \
 &gt; <b>evaluation.gp.geneid.pmarinus</b>



<b> SN    SP    CC    SNe    SPe   SNSP  raME  raWE  SNg   SPg   SNSPg raMG  raWG  raJG  raSG</b>
<b>0.92  0.90  0.84  0.72   0.71   0.72  0.10  0.12  0.38  0.28  0.33  0.00  0.27  1.00  1.01</b>



SN  = sensitivity nucleotide level
SP  = specificity nucleotide level
CC  = correlation SN/SP
SNe  = sensitivity exon level
SPe  = specificity exon level
SNSP  = correlation SNe/Spe
raME  = ratio missing exons
raWE  = ratio wrong exons
SNg = sensitivity gene level
SPg  = specificity gene level
SNSPg = correlation SNg/SPg
raMG  = ratio missing genes
raWG  = ratio wrong genes
raJG  = ratio joined genes
raSG  = ratio split genes
</pre>
</font><br><br>

As the end of the training/evaluation protocol the user should have a <tt>geneid</tt> parameter file which is rather optimized for the species of interest. The average prediction performance observed for <i>P. marinus</i> is fairly typical for a <tt>geneid</tt> parameter file (80-90% nucleotides, 70-80% exons and 30-40% genes accurately predicted) given a species of this complexity. (<a href="./docs/training/parameter/evaluation.gp.geneid.pmarinus">evaluation.gp.geneid.pmarinus</a>) <br><br>

<b>NOTE:</b> There will also be instances in which the user will only have access to a limited amount of gene models and will not therefore be able to set aside sequences for testing the newly developed parameter file. In these cases to reduce the bias that would arise from testing accuracy on the same sequences as those on the training set it is recommended that the user apply a "leave-one-out" testing strategy. In this strategy one sequence at a time will be excluded from the training process and the accuracy subsequently determined on the excluded sequence.  This process is then repeated for every sequence in the set. <br>
If the user requires help with any aspect of the <tt>geneid</tt> training process or in testing the accuracy of any newly developed <tt>geneid</tt> parameter file, for example by using this bootstrapping leave-one-out strategy she should contact <a href="MAILTO:gmaster@crg.es" onmouseover="window.status='Contact with our webmaster';">us</a> for assistance.<br><br>

<p>&nbsp;<br class="hh">
If you encounter problems using <tt>geneid</tt>, or have suggestions on how to improve it  send an  e-mail to
<a href="MAILTO:geneid@crg.es">geneid@crg.es</a>
</p>


<table width="100%" cellspacing="0" cellpadding="0" border="0">
<tbody><tr>
<td class="section" border="0" cellpadding="0" cellspacing="0" width="80%" align="LEFT">
<font class="K" size="5"><a name="refs">References</a></font>
</td>
<td class="section" border="0" cellpadding="0" cellspacing="0" width="20%" align="RIGHT">
<a href="index.html#TOP" onmouseover="window.status='TOP:INDEX';">
<img class="pnt" src="/g_icons/top.gif" width="15" height="15" border="0"></a>
</td></tr>
</tbody></table>
<p>&nbsp;<br class="hh">

</p><ul class="lst">

<li> E. Blanco, G. Parra and R. Guig�, <br class="hh">
      "Using geneid to Identify Genes.", <br class="hh">
      <b>In</b> A. Baxevanis, editor: <br class="hh">
      <i>Current Protocols in Bioinformatics.</i> Unit 4.3. <br class="hh">
      John Wiley &amp; Sons Inc., New York (2002) (in press) <br><br class="hh"></li>

<li> E. Blanco, G. Parra, S. Castellano, J.F. Abril,
     M. Burset, X. Fustero, X. Messeguer and R. Guigó <br class="hh">
     "Gene Prediction in the Post-Genomic Era." <br class="hh">
      IX<sup style="font-size: 9pt; font-style: italic;"> th &nbsp;</sup>ISMB (Poster), Copenhagen, Denmark (2001)<br><br class="hh"> </li>


<li> G. Parra, E. Blanco, and R. Guig�, <br class="hh">
     "Geneid in <i> Drosophila</i>", <br class="hh">
     <i>Genome Research</i> 10(4):511-515 (2000). <br><br class="hh"></li>

<li> R. Guig�,  <br class="hh">
     "Assembling genes from predicted exons in linear time with dynamic programming",   <br class="hh">
     <i>Journal of Computational Biology</i>, 5:681-702 (1998). <br><br class="hh"></li>


<li> M. Burset and  R. Guig�   <br class="hh">
     "Evaluation of gene structure prediction programs",  <br class="hh">
     <i> Genomics</i>, 34(3):353-367 (1996). <br><br class="hh"></li>


<li> R. Guig�, S. Knudsen, N. Drake, and T. F. Smith,   <br class="hh">
     "Prediction of gene structure",  <br class="hh">
     <i>Journal of Molecular Biology</i>, 226:141-157 (1992). <br></li>


</ul>

<p></p>

<table width="100%" cellspacing="0" cellpadding="0" border="0">
<tbody><tr>
<td class="section" border="0" cellpadding="0" cellspacing="0" width="80%" align="LEFT">
<font class="K" size="5"><a name="ack">Authors and acknowledgements</a></font>
</td>
<td class="section" border="0" cellpadding="0" cellspacing="0" width="20%" align="RIGHT">
<a href="index.html#TOP" onmouseover="window.status='TOP:INDEX';">
<img class="pnt" src="/g_icons/top.gif" width="15" height="15" border="0"></a>
</td></tr>
</tbody></table>
<p>&nbsp;<br class="hh">
The current version of <tt>geneid</tt> has been written by
<a href="MAILTO:eblanco@imim.es"><b>Enrique Blanco</b></a>,
<a href="MAILTO:eblanco@imim.es"><b>Tyler Alioto</b></a> and
<a href="MAILTO:rguigo@imim.es"><b>Roderic Guigó</b>.</a> <br>
The parameter files have been constructed by
<a href="MAILTO:gparra@imim.es"><b>Genis Parra</b></a>,
<a href="MAILTO:tyler.alioto@crg.es"><b>Tyler Alioto</b></a>
and <a href="MAILTO:francisco.camara@crg.es"><b>Francisco Camara</b></a>. <br>
With contributions from Josep F.Abril, Moises Burset and Xavier Messeguer. <br><br></p><hr><br>
This training tutorial document was prepared by:
<a href="MAILTO:francisco.camara@crg.es"><b>Francisco Camara</b></a>. <br>
<center>
<b>CopyRight © 2002</b> <br><br>

<font size="4"><tt>geneid</tt> is under <a href="/main/GNU-GPL.html" onmouseover="window.status='GNU General Public License';"> GNU General Public License</a></font>.
</center>
<p></p>

</td>