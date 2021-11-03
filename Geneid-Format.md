# Geneid output format (Description)  

[Return](https://github.com/Victorg1999/geneid/wiki/Chapter-4)

<table border=0 cellpadding=15>
<tr>
<td align=center>
<font color="red">Gene extracted from human Chromosome 22 predictions (geneid format)
</td>
<tr>
<td bgcolor=black>
<font size=3 color="white">
<b>
<pre>
<font color="#A0A0A0"># Gene 10 (Forward). 5 exons. 787 aa. Score = 39.46</font>
   <font color="orange">First</font> <font color="lightblue">13358069 13358945</font> <font color="red">18.58</font> <font color="yellow">+</font> <font color="blue">0 1</font>  <font color="#A000F0">5.78  3.15 45.54  0.00</font> <font color="lightgreen">AA   1:293</font> <font color="magenta">gene_10</font>
<font color="orange">Internal</font> <font color="lightblue">13359480 13359693</font>  <font color="red">1.17</font> <font color="yellow">+</font> <font color="blue">2 2</font> <font color="#A000F0">-2.83  0.56 18.82  0.00</font> <font color="lightgreen">AA 293:364</font> <font color="magenta">gene_10</font>
<font color="orange">Internal</font> <font color="lightblue">13359779 13360175</font>  <font color="red">4.51</font> <font color="yellow">+</font> <font color="blue">1 0</font>  <font color="#A000F0">0.30 -1.47 26.77  0.00</font> <font color="lightgreen">AA 364:496</font> <font color="magenta">gene_10</font>
<font color="orange">Internal</font> <font color="lightblue">13368380 13368662</font>  <font color="red">8.38</font> <font color="yellow">+</font> <font color="blue">0 1</font>  <font color="#A000F0">3.02  2.87 25.87  0.00</font> <font color="lightgreen">AA 497:591</font> <font color="magenta">gene_10</font>
<font color="orange">Terminal</font> <font color="lightblue">13370754 13371343</font>  <font color="red">6.83</font> <font color="yellow">+</font> <font color="blue">2 0</font>  <font color="#A000F0">6.09  0.00 21.71  0.00</font> <font color="lightgreen">AA 591:787</font> <font color="magenta">gene_10</font>
<font color="lightgreen">
<font color="#A0A0A0">>chr22|geneid_v1.2_predicted_protein_10|787_AA</font>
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
FPSHKE*</font></pre></b></font></td>
</table>

## Description of columns (geneid format)

| Type | Type of predicted exon: First, Internal, Terminal or Single |
| --- | --- |
| Positions | Start and finish positions of current exon |
| Score | Score (reliability) of this exon |
| Strand | Reading sense: forward or reverse |
| Frame | Left uncomplete codon length in this exon |
| Remainder | Right uncomplete codon length in this exon |
| Partial scores: | Scores (log likelihood) from: Score for both signals defining exon, Protein coding potential (exon content) , Homology information score (blast HSPs): provided by user|
| AA | Amino acids corresponding to the exon translation |
| Key | Gene identifier |


[Back to top](#top) 

Enrique Blanco Garcia © 2003  