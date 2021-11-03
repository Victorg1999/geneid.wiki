<html>
<head>

</head>

<BODY 
TEXT color ="blue"
BGCOLOR="white"
LINK="black"
VLINK="black"
ALINK="black">

<center>
<table border=0 width=700>
<tr>
<td align=left>
<font face=courier size=5 color=red>SearchEvidenceExons.c</font>
</td>
<td align=right>
<font face=courier size=3>geneid v 1.2</font>
<font face=arial black size=3>source documentation</font>
</td>
</table>

[INDEX](https://github.com/Victorg1999/geneid/wiki/Chapter-9)

<table border=0 width=700 cellpadding=10>
<tr>
<td bgcolor=orange><font face="arial black" size=3>Description:</font></td>
<tr>
<td>
<div class="bulk"><font face="arial black" size=2>
Management of how many annotations are going to be included in the
current split together with ab initio predictions, depending on their
positions (range l1,l2).
</font>
</div>
</td>
<tr>
<td bgcolor=orange><font face="arial black" size=3>Briefing:</font></td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
void SearchEvidenceExons(packExternalInformation* p, 
                         packEvidence* evidence,
                         long l2)
</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
Extracting the block (list) of annotations useful to 
integrate in the current fragment with the ab initio predictions. 
This block is defined by the counters i1vExons and i2vExons.
</font>
</div>
</td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
void SwitchCounters(packExternalInformation* p)
</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
Prepare to process the next block of annotations from i2vExons up to forward
in the following fragment of sequence.
</font>
</div>
</td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
void resetEvidenceCounters(packExternalInformation* p)
</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
First block of annotations to be processed.
</font>
</div>
</td>
</table>

<table border=0>
<tr>

</table>

[Back to top](#top)

Enrique Blanco Garcia &copy; 2003
</center>
</body>
</html>