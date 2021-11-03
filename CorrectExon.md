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
<font face=courier size=5 color=red>CorrectExon.c</font>
</td>
<td align=right>
<font face=courier size=3>geneid v 1.1</font>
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
Fixing the coordinates for predicted exons. Arrays and most processing in
language C start in 0 to L-1, while positions of predictions in the real
sequence ranges from 1 to L. Moreover, stop codons are included into the
Terminal exons, Single Genes and ORFs.
</font>
</div>
</td>
<tr>
<td bgcolor=orange><font face="arial black" size=3>Briefing:</font></td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
void CorrectExon(exonGFF* e) 
</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
Increase/decrease positions (offset1, offset2) due to the C offset in the
arrays. Include stop codon in Terminal exons and Single genes.
</font>
</div>
</td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
void CorrectORF(exonGFF* e) 
</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
Increase/decrease positions (offset1, offset2) due to the C offset in the
arrays. Stop codon included. 
</font>
</div>
</td>
</table>

<table border=0>
<tr>

</table>

[Back to top](#top)

Enrique Blanco Garcia &copy; 2001<br><p><br><p>
</center>
</body>
</html>