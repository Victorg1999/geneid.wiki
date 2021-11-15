**Geneid v 1.2 Documentation**

* * *

&emsp;&emsp;&emsp;&emsp;&emsp;
&emsp;&emsp;&emsp;&emsp;&emsp;
<u>**Enrique Blanco García · Genís Parra · Roderic Guigó Serra**</u>

<p align="center"> 
<img src="https://github.com/Victorg1999/geneid/blob/master/geneid.jpg">
</p>

<u>**Table of contents**</u>

1.  [Description](#description)
2.  [Main Features](#main-features)
3.  [Examples](#examples)
4.  [Training Geneid](#training-geneid)
5.  [Gene predictions on genomes](#gene-predictions-on-genomes)
6.  [Accuracy](#accuracy)
7.  [Speed](#speed)
8.  [Source Code Distribution](#source-code-distribution)
9.  [Geneid Parameter Files](#geneid-parameter-files)
10. [Web Server](#web-server)
11. [If you encounter problems](#if-you-encounter-problems)
12. [References](#references)
13. [Authors and acknowledgements](#authors-and-acknowledgements)
122.  [geneid on line](#geneid-on-line)
123.  [Geneid authors email address](#geneid-authors-email-address)

# Description

<tt>Geneid</tt> is a program to predict genic elements as splice sites, exons and genes, along eukaryotic DNA sequences. <tt>geneid</tt> offers some type of support to integrate predictions from multiple sources and allows to improve the quality of predictions by using sequence homology information.  

<p>
Designed with a hierarchical structure. 
<ol>
<li>In the first step, splice sites, start
and stop codons are predicted and scored along the sequence using
Position Weight Arrays (PWAs).</li>

<li>In the second step, exons are built from the sites.
Exons are scored as the sum of the scores of the defining sites, plus the the
log-likelihood ratio of a Markov Model for coding DNA.</li> 

<li>Finally, from the set of predicted exons,
the gene structure is assembled, maximizing the sum of the scores of the assembled exons.</li>
</ol> 
<tt>Geneid</tt>
offers some type of support to integrate predictions from multiple source via external <tt>gff</tt>
files and the redefinition of the general gene structure or model is also feasible.
The accuracy of <tt>geneid</tt> compares favorably to that of other existing tools, but
<tt>geneid</tt> is likely more efficient in terms of speed and memory usage.
<br><br>
Currently, <tt>geneid v1.2</tt> analyzes the whole human genome in 3 hours (approx. 1 Gbp / hour) on a processor Intel(R) Xeon CPU 2.80 Ghz.
<br><br>
</p>

The program is written in **ANSI C** and runs on UNIX operating systems such as Linux, Solaris or Irix. Installation, setup and usage are pretty fast and simple and there is a wide range of options to configure the behaviour of the program engine.  
<br>
<tt>Geneid</tt> source code, compiled binaries and documentation are available under the **GNU GENERAL PUBLIC LICENSE.**  

Comments, suggestions and other questions will be warmly welcomed by the authors.

# Main Features

<ul class="lst">

<li><tt>geneid</tt> accuracy compares to that of other existing
"ab initio" gene prediction tools.</li>
<br>
<li><tt>geneid</tt> is very efficient in terms of speed and memory usage. In
practice, <tt>geneid</tt> can analyze chromosome size sequences at a rate of
about 1 Gbp per hour on the Intel(R) Xeon CPU 2.80 Ghz. For the largest
human chromosome (chr1), it requires 1/2 Gbyte of RAM plus the size of the Fasta
sequence.
.<br></li>
<br>
<li> <tt>geneid</tt> offers support to integrate predictions from multiple sources
(ESTs, blast HSPs) and to reannotate genomic sequences, via external <tt>gff</tt> files
and together with the redefinition of the "gene model". <br></li>
<br>
<li> <tt>geneid</tt> output can be customized to different levels of
detail, including exhaustive listing of potential signals and exons. Furthermore,
several output formats as gff or  XML are available.<br></li>
<br>
<li> There are available parameter files in <tt>geneid v 1.2</tt> for <em>Drosophila Melanogaster</em>,
<em>human</em> (which can be also used for vertebrate genomes), <em>Dictyostelium discoideum</em>
and <em>Tetraodon nigroviridis</em> (which can be used for <em>Fugu rubripes</em>) among many others for species spanning the four "classical" kingdoms. The additional currently available parameter files can be found under the section  "<a href="https://github.com/Victorg1999/geneid/wiki#geneid-parameter-files"><tt>geneid</tt> parameter files</a>" .<br></li>
</ul>

# Examples

##  Samples
<ul><font size="2" face="arial black">
<li> INPUT: <a href="https://github.com/Victorg1999/geneid/blob/master/docs/chapter4/sequence/test.fa">test.fa</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--prediction-of-acceptor-splice-sites">Prediction of acceptor splice sites</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--prediction-of-exons">Prediction of exons</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--gene-prediction">Gene prediction</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--geneid-samples-re-annotation">Improving gene prediction by using re-annotation</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--geneid-samples-homology-information">Improving gene prediction by using homology information</a>
</li></font></ul>

##  Formats
<ul><font size="2" face="arial black">
<li><a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--geneid-format">geneid format</a> (default)
</li><li><a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--gff-output-format">gff format</a>
</li><li><a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--xml-output-format">xml format</a>
</li><li><a href="https://github.com/Victorg1999/geneid/wiki/Running-geneid#--geneid-extended-output-format">extended format (geneid and gff formats)</a>
</li></font></ul>

# Training Geneid

<p>&nbsp;<br class="hh">
In order to build a parameter file for <tt>geneid</tt> it is necessary to "train" the program and parameter configurations exist for a number of eukaryotic species. Training basically consists of computing position weight matrices (PWMs) or Markov models for the splice sites and start codong and deriving a model for coding DNA (generally a Markov model of order 4 or 5). The basic requirements for a training set is an annotation file (preferably in <tt>geneid</tt> gff format and a set of fasta sequences corresponding to the gene models in the annotation file.<br>
Generally as few as 100 gene models could be enough to build a reasonably accurate <tt>geneid</tt> parameter file, but generally a user would want to have as many sequences  as possible (&gt; 500) to build an optimally accurate matrix and also to be able to set aside some of the gene models for testing purposes (see training document).<br><br>
If a user wants to evaluate the accuracy of the newly developed parameter file she will also require an annotation file and fasta files corresponding to the sequences in the evaluation set. However if a user only has a limited number of gene models to train <tt>geneid</tt> with (generally &lt; 500 sequences) she can use a "leave-one-out strategy" for evaluating the accuracty (more information in the training tutorial).<br>

The user can go through an example of a typical <tt>geneid</tt> "training" protocol  (Training <tt>geneid</tt> for the parasite <i>Perkinsus marinus</i>)  by following this <a href="https://github.com/Victorg1999/geneid/wiki/Geneid-Training-Tutorial">tutorial</a><br><br>
</p>

# Gene predictions on genomes

<p>&nbsp;<br class="hh">
This <a href="https://github.com/Victorg1999/geneid/wiki/Gene-predictions-on-whole-genomes">link</a> contains the set of predicted genes
using <tt>geneid</tt> on the recently sequenced genomes (<i>Drosophila melanogaster, Homo sapiens, Mus musculus,
Fugu rubripes or Dictyostelium discoideum</i>) for some of their most common releases.
</p>

# Accuracy

<p>&nbsp;<br class="hh">
Because of the lack of well annotated large genomic sequences, it is
difficult to assess the accuracy of "ab initio" gene finders. We have
attempted to analyze the accuracy of geneid in a number of different
sets. We believe  that in the analysis of large genomic sequences <tt>geneid</tt> may be superior to other existing tools.  A side by side comparison with
<tt>genscan</tt> can be found <a href="https://github.com/Victorg1999/geneid/wiki/geneid-Accuracy">here.</a>
</p>

# Speed

<p>&nbsp;<br class="hh">
The benchmark sequence is the human Chromosome 1 (239 Mb) extracted from <br>the <em>goldenPath-UCSC assembly
(July 2003 release)</em>:
</p>

<table class="text" cellspacing="10" cellpadding="5" border="0" bgcolor="#00BFCD">
<tbody><tr>
<td>
<b>Computer</b>
</td>
<td align="center">
<font size="1">Intel Pentium Intel(R) Xeon CPU 2.80 Ghz. 4Gb RAM</font>
</td>
</tr><tr>
<td>
<b>CPU/real time(s)</b>
</td>
<td>
1025 / 1045 secs
</td>
</tr></tbody></table>

# Source Code Distribution

<p>&nbsp;<br class="hh">
<tt>geneid</tt> distributions contains several directories and files compressed in
<tt>tar.gz</tt> file. Source code and documentation files are included in the distribution,
as well as several parameters files and other extra information.
<br><br>
All of the files can be obtained from our <a href="https://genome.crg.es/pub/software/geneid/">ftp server</a>: <br>
</p>

<p><b>Cummulative change log: </b><a href="https://genome.crg.es/software/geneid/ChangeLog">ChangeLog</a>
</p>

<p>
<tt>geneid v 1.4:</tt>
</p>

<ul>
<details close>
<summary><em><tt>geneid v 1.4.4</tt> full distribution: source code and documentation</em></summary>
<br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.4.4.Jan_13_2011.tar.gz">[DOWNLOAD]</a> <br><br>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum  geneid_v1.4.4.Jan_13_2011.tar.gz</font><br><br>
<font color="green">-&gt; 05c00f283a8fa996418aff0bc8db1c6d</font>
</blockquote>
</details close>
</ul>

<br>

<ul>
<details close>
<summary> <tt>geneid v 1.4.4 (current development version):</tt></summary>
<p>
<br>
</p>
<em><tt>geneid v 1.4.4</tt> full distribution: source code and documentation</em><br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.4.4.Jan_13_2011.tar.gz">[DOWNLOAD]</a> <br><br>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum  geneid_v1.4.4.Jan_13_2011.tar.gz</font><br><br>
<font color="green">-&gt; 05c00f283a8fa996418aff0bc8db1c6d</font>
</blockquote>
</details close>
</ul>

<br>

<p>
<tt>geneid v 1.3:</tt>
</p>

<ul>
<details close>
<summary> <tt>geneid v 1.3 preview release 3 (version used for NGASP phase II category 4):</tt></summary>
<p>
<br>
</p>
<em><tt>geneid v 1.3</tt> full distribution: source code and documentation</em><br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.3.Mar_30_2007.tar.gz">[DOWNLOAD]</a> <br><br>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum geneid_v1.3.Mar_30_2007.tar.gz</font><br><br>
<font color="green">-&gt; 10cad4e6ae25a57fcc6bb062692626ae</font>
</blockquote>
</summary>
</ul>

<br>

<ul>
<details close>
<summary> <tt>geneid v 1.3 preview release 1 (version used for NGASP phase I category 1):</tt></summary>
<em><tt>geneid v 1.3</tt> full distribution: source code and documentation</em><br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.3.Dec_21_2006.tar.gz">[DOWNLOAD]</a> <br><br>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum geneid_v1.3.Dec_21_2006.tar.gz</font><br><br>
<font color="green">-&gt; 1ff0f870e5ec5a553e4603102a9d7c62</font>
</blockquote>
</details close>
</ul>

<br>

<p>
<tt>geneid v 1.2:</tt>
</p>

<ul>
<details close>
<summary> <em><tt>geneid v 1.2</tt> full distribution: source code and documentation</em></summary>
<br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.2.March_1_2005.tar.gz">[DOWNLOAD]</a> <br><br>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum geneid_v1.2.March_1_2005.tar.gz</font><br><br>
<font color="green">-&gt; 6f350210ead7e49ac76be1fd17ef91f9</font>
</blockquote>
<br>
<li>
<em><tt>geneid v 1.2</tt> Solaris 64-bits distribution</em><br>
(Makefiles optimized by Mithun Sridharan, Sun Microsystems GmbH)<br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.2.Solarisx64.Jun_07_2006.tar.gz">[FULL VERSION - DOWNLOAD]</a>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.2.Solarisx64.Jun_07_2006">[BINARY FILE]</a>
</li><br>

<li>
<em><tt>geneid v 1.2</tt> Linux binary</em>  (gcc version 3.3.1)<br>
<a href="https://genome.crg.es/pub/software/geneid/geneid.March_1_2005">[DOWNLOAD]</a>
</li><br>

<li>
<em><tt>geneid v 1.2</tt> documentation (HTML)</em> <br>
<a href="https://github.com/Victorg1999/geneid/wiki">[READ]</a><br></li>
</details close>
</ul>

<br>

<p>
<a href="https://github.com/Victorg1999/geneid/wiki/How-to-install-geneid">Instructions to install <tt>geneid</tt></a> in your computer. <br class="hh">
</p>

<details close>

<summary><i>Geneid</i> Chapter's Documentation</summary><br>

[1. Signals, exons and genes](https://github.com/Victorg1999/geneid/wiki/Signals,-exons-and-genes)<br>
[2. How to install geneid](https://github.com/Victorg1999/geneid/wiki/How-to-install-geneid)<br>
[3. Running Geneid](https://github.com/Victorg1999/geneid/wiki/Running-geneid)<br>
[4. Assembling predicted exons into gene structures](https://github.com/Victorg1999/geneid/wiki/Assembling-predicted-exons-into-gene-structures)<br>
[5. Introducing external information: annotations](https://github.com/Victorg1999/geneid/wiki/Introducing-external-information:-annotations)<br>
[6. Using sequence homology information](https://github.com/Victorg1999/geneid/wiki/Using-sequence-homology-information)<br>
[7. Geneid parameter file](https://github.com/Victorg1999/geneid/wiki/Geneid-parameter-file)<br>
[8. Source Code Documentation](https://github.com/Victorg1999/geneid/wiki/Source-Code-Documentation)<br>
[9. Geneid History](https://github.com/Victorg1999/geneid/wiki/Geneid-History)<br>

</details close>

<hr>

<p>
<b>Old releases:</b> <br class="hh"><br>
</p>



<ul>
<details close>
<summary> <tt>geneid v 1.1:</tt></summary>
<br>
<li><em><tt>geneid v 1.1</tt> full distribution: source code and documentation</em><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.1.Feb_26_2003.tar.gz">[DOWNLOAD]</a> <br><br></li>
<li><em><tt>geneid v 1.1</tt> Linux binary</em>  (gcc version 2.95 19990728)<br>
<a href="https://genome.crg.es/pub/software/geneid/geneid.Oct_09_2002">[DOWNLOAD]</a> <br><br></li>
<br>
<li><em><tt>geneid v 1.1</tt> documentation (HTML)</em> <br>
<a href="https://genome.crg.es/pub/software/geneid/docs.Jul_15_2002.tar.gz">[DOWNLOAD]</a>
<a href="https://github.com/Victorg1999/geneid/wiki">[READ]</a><br></li>
</details close>
</ul>

<br>

<ul>
<details close>
<summary> <tt>geneid v 1.0:</tt> </summary>
<br>
<li> <em><tt>geneid v 1.0</tt> full distribution: source code and documentation</em><br>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.0.Sep_08_2000.tar.gz">[DOWNLOAD]</a> <br></li> 

<br>

<li> <em><tt>geneid v 1.0</tt> binary files for some architectures</em> <br>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.0.Linux.Sep_08_2000.tar.gz">Linux</a>,
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.0.SGI.Sep_08_2000.tar.gz">SGI</a> and
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.0.Solaris.Aug_22_2000.tar.gz">Solaris</a>. <br></li>

<br>

<li> <em><tt>geneid v 1.0</tt> documentation (PostScript)</em> <br>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://genome.crg.es/pub/software/geneid/docs.Aug_22_2000.ps.gz">[DOWNLOAD]</a><br></li>
</ul>

<br>

<ul>
<details close>
<summary><tt>geneid v 1.0 (Parallel version):</tt></summary>
<br>
<b>Requires UNIX/LINUX pthreads library</b> <br>
<li><em><tt>geneid Parallel</tt> full distribution: source code and documentation</em> <br>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://genome.crg.es/pub/software/geneid/geneidP_v1.0.Jan_08_2001.tar.gz">[DOWNLOAD]</a> <br></li>
</details close>
</ul>

# Geneid Parameter Files

<p>&nbsp;<br class="hh">
<code>geneid</code> has been trained on several species and it is being trained
on other genomes as well. See <a href="https://github.com/Victorg1999/geneid/wiki/Geneid-parameter-file">this help</a>
for more details about the different parts of parameter files as well as their statistical meaning.
<br><br>

:information_source: 

The parameter files for <code>geneid v 1.2</code> are not compatible with previous versions 

The parameter files for <code>geneid v 1.3 and 1.4</code> are not back-compatible with previous versions, however, version 1.2 parameter files ARE forward-compatible with version 1.3 and 1.4 

<br><br>
</p>

<b>List of available parameter files (<code>geneid v 1.3 and 1.4</code>):</b>

<ul>
<li><a href="https://genome.crg.es/pub/software/geneid/human.070123.param">Homo sapiens</a> (suitable for vertebrates) (UPDATED - January 2nd, 2007)
</li><li><a href="https://genome.crg.es/pub/software/geneid/drosophila.U12.070102.param">Drosophila melanogaster</a> (suitable for fly and mosquito) (UPDATED - January 2nd, 2007)
</li><li><a href="https://genome.crg.es/pub/software/geneid/apisumGCAG.param_Jun_27_2008">Acyrthosiphon pisum</a> (This version of the aphid parameter file detects GC donors and requires <code>geneid v 1.3 and above</code>)
</li></ul>

<b>List of available ANIMAL parameter files (<code>geneid v 1.2 and above</code>):</b>

<ul>
<li><a href="https://genome.crg.es/pub/software/geneid/human.param.Feb_22_2006">Homo sapiens</a> (suitable for vertebrates) (UPDATED - February 22nd, 2006)
</li><li><a href="https://genome.crg.es/pub/software/geneid/tetraodon.param.Apr_22_2004">Tetraodon nigroviridis</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/lloa.param.Jan_27_2010">Loa loa</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/celegans.param.Dec_20_2006">Caenorhabditis elegans</a>  (UPDATED - December 20th, 2006)
</li><li><a href="https://genome.crg.es/pub/software/geneid/cintestinalis.param_Apr_26_2006">Ciona intestinalis</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/odioica.param_Nov_10_2006">Oikopleura dioica</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/sjaponica.param.Sep_9_2005">Schistosoma japonicum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/dlongipes.param.Oct_18_2012">Dinoponera longipes</a> (dino ant)
</li><li><a href="https://genome.crg.es/pub/software/geneid/nvitripennis.param.Oct_6_2008">Nasonia vitripennis</a> (parasitoid wasp species)
</li><li><a href="https://genome.crg.es/pub/software/geneid/pcanadensis.Jul_13_2012">Polistes canadensis</a>  (red paper wasp)
</li><li><a href="https://genome.crg.es/pub/software/geneid/poccidentalis.Feb_13_2017">Polybia occidentalis</a>  (camoati wasp) (NEW - Feb 13th, 2017)
</li><li><a href="https://genome.crg.es/pub/software/geneid/mcingulata.Feb_13_2017">Metapolybia cingulata</a>  (paper wasp) (NEW - Feb 13th, 2017)
</li><li><a href="https://genome.crg.es/pub/software/geneid/lflavolineata.param.Nov_29_2017">Liostenogaster flavolineata</a>  (tropical hover wasp) (NEW - Nov 29th, 2017)
</li><li><a href="https://genome.crg.es/pub/software/geneid/hsaltator.param.Jun_26_2012">Harpegnathos saltator </a> 
</li><li><a href="https://genome.crg.es/pub/software/geneid/dmelanogaster.param.Nov_13_2015">Drosophila melanogaster</a> (suitable for species of fly and mosquito) (UPDATED: Nov 13, 2015)
</li><li><a href="https://genome.crg.es/pub/software/geneid/cpipiens.param.Jan_23_2007">Culex pipiens</a> (suitable for species of mosquito)
</li><li><a href="https://genome.crg.es/pub/software/geneid/amel.param.Jan_15_2011">Apis mellifera</a> (European honey bee) 
</li><li><a href="https://genome.crg.es/pub/software/geneid/adorsata.param.Nov_6_2014">Apis dorsata</a> (Giant bee)
</li><li><a href="https://genome.crg.es/pub/software/geneid/aflorea.param.Nov_27_2014">Apis florea</a> (Dwarf bee)
</li><li><a href="https://genome.crg.es/pub/software/geneid/bimpatiens.param_May_24_2011">Bombus impatiens</a> (common eastern bumble bee)
</li><li><a href="https://genome.crg.es/pub/software/geneid/bterrestris.param_Jul_14_2011">Bombus terrestris</a> (buff-tailed bumble bee)
</li><li><a href="https://genome.crg.es/pub/software/geneid/apisum.param_Jun_26_2008">Acyrthosiphon pisum</a> (pea aphid)
</li><li><a href="https://genome.crg.es/pub/software/geneid/ccedri.param.May_26_2014">Cinara cedri</a> (aphid species)
</li><li><a href="https://genome.crg.es/pub/software/geneid/rechinopus.param.Jul_20_2016">Rhizoglyphus echinopus</a> (bulbmite) (NEW - July 20th, 2016)
</li><li><a href="https://genome.crg.es/pub/software/geneid/atosichella.param.Jun_25_2018">Aceria tosichella</a> (NEW - June 25th, 2018)
</li><li><a href="https://genome.crg.es/pub/software/geneid/gbullatarudis.param.May_29_2018">Gyrodactylus bullatarudis</a> (NEW - May 29th, 2018)
</li></ul>

<b>List of available PROTIST parameter files (<code>geneid v 1.2 and above</code>):</b>

<ul>
<li><a href="https://genome.crg.es/pub/software/geneid/dictyostelium.param.Mar_8_2006">Dictyostelium discoideum</a> 
</li><li><a href="https://genome.crg.es/pub/software/geneid/pmarinus.param.Feb_8_2007">Perkinsus marinus</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/pvivax.param_May_31_2011">Plasmodium vivax</a> 
</li><li><a href="https://genome.crg.es/pub/software/geneid/plasmodium.param.Apr_22_2004">Plasmodium falciparum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/tbrucei.param.Feb_7_2006">Trypanosoma brucei</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/bhominis.param.Oct_16_2008">Blastocystis hominis</a> 
</li><li><a href="https://genome.crg.es/pub/software/geneid/cubiquitum.param.Sep_3_2018">Cryptosporidium ubiquitum</a> (NEW - September 3rd, 2018)
</li><li><a href="https://genome.crg.es/pub/software/geneid/cparvum.param.Sep_3_2018">Cryptosporidium parvum</a> (NEW - September 3rd, 2018)
</li><li><a href="https://genome.crg.es/pub/software/geneid/ptetraurelia.param.Mar_5_2005">Paramecium tetraurelia</a> (uses codon table 6 -only TGA is a stop codon-. Please contact us for modified version of geneid required to predict on this species)
</li><li><a href="https://genome.crg.es/pub/software/geneid/tthermophila.Feb_2_2012">Tetrahymena thermophila</a> (uses codon table 6 -only TGA is a stop codon-. Please contact us for modified version of geneid required to predict on this species)
</li></ul>


<b>List of available PLANT parameter files (<code>geneid v 1.2 and above</code>):</b>

<ul>
<li><a href="https://genome.crg.es/pub/software/geneid/taestivum.param.Feb_12_2014">Triticum aestivum</a> (wheat) (UPDATED - February 12th, 2014)
</li><li><a href="https://genome.crg.es/pub/software/geneid/rice.param.Aug_3_2004">Oryza sativa</a> (rice)
</li><li><a href="https://genome.crg.es/pub/software/geneid/bdistachyon.param.Feb_14_2012">Brachypodium distachyon</a>  (a grass spp.)
</li><li><a href="https://genome.crg.es/pub/software/geneid/solanaceae.param.Oct_10_2005">Solanaceae</a> (suitable for species of tomato, potato, tobacco and petunia)
</li><li><a href="https://genome.crg.es/pub/software/geneid/slycopersicum.param_Jan_16_2008">Solanum lycopersicum</a> (tomato) 
</li><li><a href="https://genome.crg.es/pub/software/geneid/stuberosum.param.Feb_17_2011">Solanum tuberosum</a> (potato)
</li><li><a href="https://genome.crg.es/pub/software/geneid/pvulgaris.param.Sep_29_2011">Phaseolus vulgaris</a> (common bean)
</li><li><a href="https://genome.crg.es/pub/software/geneid/cmelo.param.Jan_21_2011">Cucumis melo</a> (melon) (UPDATED - January 21st, 2011)
</li><li><a href="https://genome.crg.es/pub/software/geneid/cucurbitaceae.param.Aug_14_2009">Cucumis spp.</a> (suitable for species of melon and cucumber)
</li><li><a href="https://genome.crg.es/pub/software/geneid/vvinifera.param.Jan_12_2007">Vitis vinifera</a> (grape)
</li><li><a href="https://genome.crg.es/pub/software/geneid/arabidopsis.param.Aug_4_2004">Arabidopsis thaliana</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/ccrispus.param.Mar_20_2009">Chondrus crispus</a> (red algae)
</li><li><a href="https://genome.crg.es/pub/software/geneid/macuminata.param.Jun_9_2010">Musa acuminata</a> (banana tree)
</li></ul>


<b>List of available FUNGI parameter files (<code>geneid v 1.2 and above</code>):</b>

<ul>
<li><a href="https://genome.crg.es/pub/software/geneid/aspergillus.param.Mar_5_2004">Emericella nidulans</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/neurospora.param.Mar_1_2004">Neurospora crassa</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/cneoformans.param.Jul_10_2006">Filobasidiella neoformans</a>  
</li><li><a href="https://genome.crg.es/pub/software/geneid/cinereus.param.Apr_14_2004">Coprinopsis cinerea</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/chaetomium.param.Mar_24_2005">Chaetomium globosum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/snodorum.param.Apr_18_2005">Stagonospora nodorum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/roryzae.param.May_12_2005">Rhizopus oryzae</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/ssclerotiorum.param.Jun_7_2005">Sclerotinia sclerotiorum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/hcapsulatum.param.Oct_6_2005">Histoplasma capsulatum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/cimmitis.param.Oct_6_2005">Coccidioides immitis</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/sjaponicus.param_Oct_12_2006">Schizosaccharomyces japonicus</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/pinfestans.param.Nov_9_2006">Phytophthora infestans</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/bdendrobatidis.param.Dec_4_2006">Batrachochytrium dendrobatidis</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/pgraminis.param.Jan_26_2007">Puccinia graminis</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/foxysporum.param.Feb_8_2012">Fusarium oxysporum</a> 
</li><li><a href="https://genome.crg.es/pub/software/geneid/pcucumerina.param.Jul_5_2013">Plectosphaerella cucumerina</a>
</li></ul>

<b>List of available parameter files for OLDER VERSION OF GENEID (<code>geneid v 1.1</code>):</b>

<ul>
<li><a href="https://genome.crg.es/pub/software/geneid/human.param.Mar_28_2003">Homo sapiens</a> (suitable for vertebrates)
</li><li><a href="https://genome.crg.es/pub/software/geneid/drosophila.param.Mar_28_2003">Drosophila melanogaster</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/tetraodon.param.Dec_8_2003">Tetraodon nigroviridis</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/dictyostelium.param.Mar_28_2003">Dictyostelium discoideum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/plasmodium.param.Mar_28_2003">Plasmodium falciparum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/wheat.param.Nov_4_2003">Triticum aestivum</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/celegans.param.Mar_10_2004">Caenorhabditis elegans</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/arabidopsis.param.Jun_6_2003">Arabidopsis thaliana</a>
</li><li><a href="https://genome.crg.es/pub/software/geneid/rice.param.Dec_4_2003">Oryza sativa</a>
</li></ul>

# Web Server

<p>&nbsp;<br class="hh">
A <a href="https://github.com/Victorg1999/gene-id-web/blob/pre-prod/client/src/components/GeneIdFormComponent.vue"><tt>geneid</tt> web server</a> is available to submit sequences over the Internet. There is no limit to the length of the submitted sequence, other than the imposed by the Internet (except when plotting is required).
</p>

# Geneid on line

geneid homepage including more information about program such as accuracy or efficiency (benchmarking) and a geneid online webserver service are provided over there:

*   [http://www1.imim.es/software/geneid/index.html](http://www1.imim.es/software/geneid/index.html) (web)
*   [http://www1.imim.es/geneid.html](http://www1.imim.es/geneid.html) (server)

# If you encounter problems...

<p>&nbsp;<br class="hh">
If you encounter problems using <tt>geneid</tt>, or have suggestions on how to improve it  send an  e-mail to
<a href="MAILTO:geneid@crg.es">geneid@crg.es</a>
</p>

*   ftp.imim.es in the directory /pub/software/geneid

# References

<ul class="lst">

<li> E. Blanco, G. Parra and R. Guigo, <br class="hh">
      "Using geneid to Identify Genes.", <br class="hh">
      <b>In</b> A. Baxevanis, editor: <br class="hh">
      <i>Current Protocols in Bioinformatics.</i> Unit 4.3. <br class="hh">
      John Wiley &amp; Sons Inc., New York (2002) (in press) <br><br class="hh"></li>

<li> E. Blanco, G. Parra, S. Castellano, J.F. Abril,
     M. Burset, X. Fustero, X. Messeguer and R. Guigó <br class="hh">
     "Gene Prediction in the Post-Genomic Era." <br class="hh">
      IX<sup style="font-size: 9pt; font-style: italic;"> th &nbsp;</sup>ISMB (Poster), Copenhagen, Denmark (2001)<br><br class="hh"> </li>



<li> G. Parra, E. Blanco, and R. Guigo, <br class="hh">
     "Geneid in <i> Drosophila</i>", <br class="hh">
     <i>Genome Research</i> 10(4):511-515 (2000). <br><br class="hh"></li>

<li> R. Guigo,  <br class="hh">
     "Assembling genes from predicted exons in linear time with dynamic programming",   <br class="hh">
     <i>Journal of Computational Biology</i>, 5:681-702 (1998). <br><br class="hh"></li>

<li> R. Guigo, S. Knudsen, N. Drake, and T. F. Smith,   <br class="hh">
     "Prediction of gene structure",  <br class="hh">
     <i>Journal of Molecular Biology</i>, 226:141-157 (1992). <br></li>

</ul>

# Authors and acknowledgements

<p>&nbsp;<br class="hh">
The current version of <tt>geneid</tt> has been written by
<a href="MAILTO:eblanco@imim.es"><b>Enrique Blanco</b></a>,
<a href="MAILTO:eblanco@imim.es"><b>Tyler Alioto</b></a> and
<a href="MAILTO:rguigo@imim.es"><b>Roderic Guigó</b>.</a> <br>
The parameter files have been constructed by
<a href="MAILTO:gparra@imim.es"><b>Genis Parra</b></a>,
<a href="MAILTO:gparra@imim.es"><b>Tyler Alioto</b></a>
and <a href="MAILTO:fcamara@imim.es"><b>Francisco Camara</b></a>. <br>
With contributions from Josep F.Abril, Moises Burset and Xavier Messeguer. <br><br></p>


# Geneid authors email address

*   Enrique Blanco Garcia: [eblanco@imim.es](mailto:eblanco@imim.es)
*   Genis Parra Farre: [gparra@imim.es](mailto:gparra@imim.es)
*   Roderic Guigo i Serra: [rguigo@imim.es](mailto:rguigo@imim.es)

  

If you need help about geneid, send a message to:

*   [geneid@imim.es](mailto:geneid@imim.es)

<hr>

<p> This training tutorial document was prepared by: <a href="MAILTO:fcamara@imim.es"><b>Francisco Camara</b></a></p>

[Back to top](#top)

[Next Chapter](https://github.com/Victorg1999/geneid/wiki/Signals,-exons-and-genes)

Enrique Blanco Garcia © 2003