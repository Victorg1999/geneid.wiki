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
and <em>Tetraodon nigroviridis</em> (which can be used for <em>Fugu rubripes</em>) among many others for species spanning the four "classical" kingdoms. The additional currently available parameter files can be found under the section  "<a href="index.html#parameters"><tt>geneid</tt> parameter files</a>" .<br></li>
</ul>

# Examples

##  Samples
<ul><font size="2" face="arial black">
<li> INPUT: <a href="https://github.com/Victorg1999/geneid/blob/master/docs/chapter4/sequence/test.fa">test.fa</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--prediction-of-acceptor-splice-sites">Prediction of acceptor splice sites</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--prediction-of-exons">Prediction of exons</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--gene-prediction">Gene prediction</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--geneid-samples-re-annotation">Improving gene prediction by using re-annotation</a>
</li><li> <a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--geneid-samples-homology-information">Improving gene prediction by using homology information</a>
</li></font></ul>

##  Formats
<ul><font size="2" face="arial black">
<li><a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--geneid-format">geneid format</a> (default)
</li><li><a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--gff-output-format">gff format</a>
</li><li><a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--xml-output-format">xml format</a>
</li><li><a href="https://github.com/Victorg1999/geneid/wiki/1.3-Running-geneid#--geneid-extended-output-format">extended format (geneid and gff formats)</a>
</li></font></ul>

# Training Geneid

<p>&nbsp;<br class="hh">
In order to build a parameter file for <tt>geneid</tt> it is necessary to "train" the program and parameter configurations exist for a number of eukaryotic species. Training basically consists of computing position weight matrices (PWMs) or Markov models for the splice sites and start codong and deriving a model for coding DNA (generally a Markov model of order 4 or 5). The basic requirements for a training set is an annotation file (preferably in <tt>geneid</tt> gff format and a set of fasta sequences corresponding to the gene models in the annotation file.<br>
Generally as few as 100 gene models could be enough to build a reasonably accurate <tt>geneid</tt> parameter file, but generally a user would want to have as many sequences  as possible (&gt; 500) to build an optimally accurate matrix and also to be able to set aside some of the gene models for testing purposes (see training document).<br><br>
If a user wants to evaluate the accuracy of the newly developed parameter file she will also require an annotation file and fasta files corresponding to the sequences in the evaluation set. However if a user only has a limited number of gene models to train <tt>geneid</tt> with (generally &lt; 500 sequences) she can use a "leave-one-out strategy" for evaluating the accuracty (more information in the training tutorial).<br>

The user can go through an example of a typical <tt>geneid</tt> "training" protocol  (Training <tt>geneid</tt> for the parasite <i>Perkinsus marinus</i>)  by following this <a href="https://genome.crg.es/software/geneid/training.html">tutorial</a><br><br>
</p>

# Gene predictions on genomes

<p>&nbsp;<br class="hh">
This <a href="https://genome.crg.es/genepredictions/index.html">link</a> contains the set of predicted genes
using <tt>geneid</tt> on the recently sequenced genomes (<i>Drosophila melanogaster, Homo sapiens, Mus musculus,
Fugu rubripes or Dictyostelium discoideum</i>) for some of their most common releases.
</p>

# Accuracy

<p>&nbsp;<br class="hh">
Because of the lack of well annotated large genomic sequences, it is
difficult to assess the accuracy of "ab initio" gene finders. We have
attempted to analyze the accuracy of geneid in a number of different
sets. We believe  that in the analysis of large genomic sequences <tt>geneid</tt> may be superior to other existing tools.  A side by side comparison with
<tt>genscan</tt> can be found <a href="https://genome.crg.es/software/geneid/accuracy.html">here.</a>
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

<p><b>Cummulative change log: </b><a href="ChangeLog">ChangeLog</a>
</p>

<ul>
<li>
<em><tt>geneid v 1.4.4</tt> full distribution: source code and documentation</em><br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.4.4.Jan_13_2011.tar.gz">[DOWNLOAD]</a> <br><br></li>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum  geneid_v1.4.4.Jan_13_2011.tar.gz</font><br><br>
<font color="green">-&gt; 05c00f283a8fa996418aff0bc8db1c6d</font>
</blockquote>
</ul>

<br>

<ul>
<li>
<p>
<tt>geneid v 1.4.4 (current development version):</tt><br>
</p>
<em><tt>geneid v 1.4.4</tt> full distribution: source code and documentation</em><br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.4.4.Jan_13_2011.tar.gz">[DOWNLOAD]</a> <br><br></li>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum  geneid_v1.4.4.Jan_13_2011.tar.gz</font><br><br>
<font color="green">-&gt; 05c00f283a8fa996418aff0bc8db1c6d</font>
</blockquote>
</ul>

<br>

<p>
<tt>geneid v 1.3 preview release 3 (version used for NGASP phase II category 4):</tt><br>
</p>
<ul>
<li>
<em><tt>geneid v 1.3</tt> full distribution: source code and documentation</em><br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.3.Mar_30_2007.tar.gz">[DOWNLOAD]</a> <br><br></li>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum geneid_v1.3.Mar_30_2007.tar.gz</font><br><br>
<font color="green">-&gt; 10cad4e6ae25a57fcc6bb062692626ae</font>
</blockquote>
</ul>

<br>

<tt>geneid v 1.3 preview release 1 (version used for NGASP phase I category 1):</tt>
<ul>
<li>
<em><tt>geneid v 1.3</tt> full distribution: source code and documentation</em><br>
<b>(documentation does not yet reflect new features; for help, type geneid -h)</b><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.3.Dec_21_2006.tar.gz">[DOWNLOAD]</a> <br><br></li>
<b>Note: </b>Please, verify the check-sum file value<br><br>
<blockquote>
<font color="red">Type: md5sum geneid_v1.3.Dec_21_2006.tar.gz</font><br><br>
<font color="green">-&gt; 1ff0f870e5ec5a553e4603102a9d7c62</font>
</blockquote>
</ul>

<br>

<p>
<tt>geneid v 1.2:</tt><br>
</p>

<ul>
<li>
<em><tt>geneid v 1.2</tt> full distribution: source code and documentation</em><br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.2.March_1_2005.tar.gz">[DOWNLOAD]</a> <br><br></li>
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
<a href="./docs_1.2/index.html">[READ]</a><br></li>
</ul>

<br>

<p>
<a href="./docs/chapter3/index.html">Instructions to install <tt>geneid</tt></a> in your computer. <br class="hh">
</p>

<hr>

<p>
<b>Old releases:</b> <br class="hh"><br>
</p>

<p>
<tt>geneid v 1.1:</tt>
</p>

<ul>
<li>
<em><tt>geneid v 1.1</tt> full distribution: source code and documentation</em> <br>
<a href="https://genome.crg.es/pub/software/geneid/geneid_v1.1.Feb_26_2003.tar.gz">[DOWNLOAD]</a> <br></li><br>
<li>
<em><tt>geneid v 1.1</tt> Linux binary</em>  (gcc version 2.95 19990728)<br>
<a href="https://genome.crg.es/pub/software/geneid/geneid.Oct_09_2002">[DOWNLOAD]</a>
</li><br>
<li>
<em><tt>geneid v 1.1</tt> documentation (HTML)</em> <br>
<a href="https://genome.crg.es/pub/software/geneid/docs.Jul_15_2002.tar.gz">[DOWNLOAD]</a>
<a href="./docs/index.html">[READ]</a><br></li>
</ul>

<br>

<p><tt>geneid v 1.0:</tt>
</p>

<ul>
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

<p>
<tt>geneid v 1.0 (Parallel version):</tt>
<font color="red"> <b>Requires UNIX/LINUX pthreads library</b></font> <br>
</p>

<ul>
<li> <em><tt>geneid Parallel</tt> full distribution: source code and documentation</em> <br>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://genome.crg.es/pub/software/geneid/geneidP_v1.0.Jan_08_2001.tar.gz">[DOWNLOAD]</a> <br></li>
</ul>

# Geneid Parameter Files

# Geneid on line

geneid homepage including more information about program such as accuracy or efficiency (benchmarking) and a geneid online webserver service are provided over there:

*   [http://www1.imim.es/software/geneid/index.html](http://www1.imim.es/software/geneid/index.html) (web)
*   [http://www1.imim.es/geneid.html](http://www1.imim.es/geneid.html) (server)

  

geneid distribution can be obtained through anonymous ftp to:

*   ftp.imim.es in the directory /pub/software/geneid

  

# Geneid authors email address

*   Enrique Blanco Garcia: [eblanco@imim.es](mailto:eblanco@imim.es)
*   Genis Parra Farre: [gparra@imim.es](mailto:gparra@imim.es)
*   Roderic Guigo i Serra: [rguigo@imim.es](mailto:rguigo@imim.es)

  

If you need help about geneid, send a message to:

*   [geneid@imim.es](mailto:geneid@imim.es)

[Back to top](#top)

[Next Chapter](https://github.com/Victorg1999/geneid/wiki/1.1-Signals,-exons-and-genes)

Enrique Blanco Garcia © 2003