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
<font face=courier size=5 color=red>BuildAcceptors</font>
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
Statistics about memory requirements. This option displays
the information and stops geneid running.
</font>
</div>
</td>
<tr>
<td bgcolor=orange><font face="arial black" size=3>Briefing:</font></td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
float ComputeExtraProfile(char* s,
                          long positionAcc,
                          long limitRight,
                          profile* p)

</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
Given a predicted acceptor site, search the best BPoint
or PPTract juest before the AG signal.
</font>
</div>
</td>
<tr>
<td bgcolor=orange><font face="arial black" size=3>Briefing:</font></td>
<tr>
<td><font face=courier size=4 color=red>
<pre>
long  BuildAcceptors(char* s,
                     profile* p,
                     profile* ppt,
                     profile* bp,
                     site* st,
                     long l1,
                     long l2)
</pre>
</font>
</td>
<tr>
<td bgcolor=skyblue>
<div class="bulk"><font face="arial black" size=2>
Prediction of acceptor sites, taking into account the
associated signals (BPoint, PPTract) to the characteristic
AG core.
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