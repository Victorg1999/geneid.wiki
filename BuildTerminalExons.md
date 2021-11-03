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
<font face=courier size=5 color=red>BuildTerminalExons.c</font>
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
Terminal exon construction: terminal exons are DNA regions beginning
in one acceptor site (AG) and finishing in a stop codon in frame
(TGA/TAG/TAA), not including any other previous stop codon in frame.
</font>
</div>
</td>
<tr>
<td bgcolor=orange><font face="arial black" size=3>Briefing:</font></td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
long BuildTerminalExons (site *Acceptor, long nAcceptors, 
                         site *Stop, long nStops,
                         long LengthSequence,
                         exonGFF* Exon,
                         long cutPoint)
</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
Every list of signals is sorted by position due to the signal prediction
process. For every acceptor codon there are three possible exons to build
depending on the corresponding stop in frame exists. The CutPoint value
is necessary to keep the order between the set of exons predicted on one
fragment and the set predicted on the next one. The output list of exons is
sorted by Acceptor site position.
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




