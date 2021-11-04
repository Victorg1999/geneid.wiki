
| Primer encabezado | Segundo encabezado |
| ------------- | ------------- |
| [accountc](#accountc)[[https://github.com/Victorg1999/geneid/blob/master/docs/chapter9/images/V_orange.gif]] | Contenido de la celda  |
| Contenido de la celda  | Contenido de la celda  |

# account.c

<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
To save accounting information such as statistics about amount of predicted
sites and exons or (CPU and real) time consumed for the current running. This
data will be displayed at the end of the processing (verbose mode).
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>account* InitAcc()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Allocation of accounting data structure and setting the counters (including
the time counter).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void updateTotals(account *m,
                  packSites* allSites,
                  packSites* allSites_r,
                  packExons* allExons,
                  packExons* allExons_r)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Update stats for every type of sites and exons. Compute the total number
of sites and exons (both strands and together) in the input sequence.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void cleanAcc(account* m)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Reset total number of sites and exons counters for the next input sequence.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

# BackupGenes.c

<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Data structures about predicted signals and exons are emptied and fill in
in every fragment processing, but some exons (and genes) are needed to be
used in the next split and therefore they must be temporally in the arrays
of sites and exons into the dumpster. To avoid copying twice or more times
the same exon, a hash table (DumpHash) is available to record which exons have been
already copied and their address. Gene structure (linked exons) must be
preserved between copies of genes.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long IncrMod(long x, long Modulus)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Increase values modulus an input long number.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>exonGFF* backupExon(exonGFF* E,
                    exonGFF* Prev,
                    packDump* d)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
It saves an exon (properties and sites) into the dumpster. Returns the
pointer to the new copy for this exon.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>exonGFF* backupGene(exonGFF* E, packDump* d)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
It saves the gene (exons, sites, properties) which last exon is E, into the
dumpster. For every exon of this gene, check whether it has already been
copied or not, by looking up the hash table. <font color="red">Note: Whenever
any exon of a gene is found to be in the dumpster, it is not necessary to go
on copying the rest of the gene, because, from this point, both genes will
be exactly equal (dynamic programming). This is because there is only one
best gene finished in this exon, whatever exons have forward. Obviously, this
function is recursive due to the need to conserve exon links (to backup one
exon, its previous exon must have already been copied, and therefore the
address is known).</font>
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void BackupGenes(packGenes* pg, int nclass, packDump* d)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
To save best partial assembled genes and temporary optimal gene from
packGenes structure to be used the next fragment of the input sequence. 
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void BackupArrayD(packGenes* pg, long accSearch,
                  gparam* gp, packDump* dumpster)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
From the set of exons input to genamic (gene assembling algorithm), some
ordering functions by donor (right position) are computed for every class
or assembling rule in the gene model. Most exons are used in the same
iteration where they were produced, but a few of them in the intersection
between two fragments of sequence, must be saved to be able to recover the
gene assembling process in the next iteration, checking minimum/maximum
distance requirements as well.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void cleanGenes(packGenes* pg,
                int nclass,
                packDump* dumpster)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Preparing sort-by-donor functions and best partial genes structures for
the next DNA sequence (reset counters and pointers).
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

# beggar.c

<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Statistics about memory requirements. This option displays
the information and stops geneid running.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void beggar(long L)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Estimate the memory needed to run geneid (current configuration)
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

# Build Acceptor

<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Statistics about memory requirements. This option displays
the information and stops geneid running.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>float ComputeExtraProfile(char* s,
                          long positionAcc,
                          long limitRight,
                          profile* p)

</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Given a predicted acceptor site, search the best BPoint
or PPTract juest before the AG signal.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long  BuildAcceptors(char* s,
                     profile* p,
                     profile* ppt,
                     profile* bp,
                     site* st,
                     long l1,
                     long l2)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Prediction of acceptor sites, taking into account the
associated signals (BPoint, PPTract) to the characteristic
AG core.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

# Build Initial Exons

<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Initial (first) exon construction: first exons are DNA regions beginning
in a start codon (ATG) and finishing in a donor site (GT), not including
any stop codon in frame with the translation start.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long BuildInitialExons(site *Start, long nStarts, 
                       site *Donor, long nDonors,
                       site *Stop, long nStops,
                       int MaxDonors,
                       char* Sequence,
                       exonGFF *Exon) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Every list of signals is sorted by position due to the signal prediction
process. For every Start codon, donors between the Start and the first Stop in
frame are candidates to be First exons. However, there is a limited maximum
amount of exons to build, (parameter MaxDonors), being allocated during the
processing in a local array. If there is no room for more exons beginning
by this Start, the worst donor will be rejected. The output list of exons
is sorted by Start position. According to the nucleotides at the end of the
exon, some information is computed to detect possible Stop codons when 
assembling with other exons.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

# Build Internal Exons

<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Internal exon construction: internal exons are DNA regions beginning
in a acceptor splice site (AG) and finishing in a donor site (GT),
not including any stop codon in frame. Internal exons may have the first
and the last codon uncomplete (frame and remainder). Thus, to get the true
frame, the length of the uncomplete codon must be added to the left position of the exon so that
stops in frame with this new frame can be searched. 
Two exons (E,F) are allowed to be assembled (E-F) only if remainder(E)
+ frame(F) = 3, to build a complete codon.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long BuildInternalExons(site *Acceptor, long nAcceptors, 
                        site *Donor, long nDonors,
                        site *Stop, long nStops,
                        int MaxDonors,
                        char* Sequence,
                        exonGFF* Exon)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Every list of signals is sorted by position due to the signal prediction
process. For every couple (Acceptor, Donor), three exons might be built
according to the number of frames closed by the Stops following the current
Acceptor. There is a limited maximum amount of exons to build, (parameter
MaxDonors per frame), being allocated during the processing in a local array. Moreover, a limited
minimum length required is provided (EXONLENGTH). If there is no room for
more exons beginning by this Acceptor, the worst donor will be rejected. The
output list of exons is sorted by Acceptor position. According to the nucleotides at the end of the exon, some information is computed to detect possible Stop codons when assembling with other exons.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>


# BuildORFs

<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Open Reading Frames (ORFs) construction: ORFs are DNA regions
beginning in one start codon (ATG), being as long as it is possible, finishing
with a stop codon, and not including any other previous stop codon
in frame.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long BuildORFs(site *Start, long nStarts, 
               site *Stop, long nStops,
               long cutPoint,
               exonGFF *Exon) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Every list of signals is sorted by position due to the signal prediction
process. For every start codon, looking for the first stop codon in frame
to build the ORF. The CutPoint value is necessary to keep the order
between the set of exons predicted on one fragment and the set predicted on
the next one. ORFLENGTH value checks the minimal length of a single
gene. The output list of exons is sorted by Start codon position.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>