<details close>
<summary>account.c</summary>
<br>
<details close>
<summary>Description</summary>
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
[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: account                                                      *
*                                                                        *
*   Accounting: results and run-time stats                               *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: account.c,v 1.8 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Init accounting (data structure) */
account* InitAcc()
{
  account* m; 

  /* Request memory to allocate acc. data */
  m = (account*) RequestMemoryAccounting();

  printMess("Reset accounting data");

  /* Reset counters */
  m->starts = 0;
  m->stops = 0;
  m->acc = 0;
  m->don = 0;
  m->tss = 0;
  m->tes = 0;
  m->starts_r = 0;
  m->stops_r = 0;
  m->acc_r = 0;
  m->don_r = 0;
  m->tss_r = 0;
  m->tes_r = 0;
  m->first = 0;
  m->internal = 0;
  m->terminal = 0;
  m->single = 0;
  m->orf = 0;
  m->zle = 0;
  m->utr = 0;
  m->first_r = 0;
  m->internal_r = 0;
  m->terminal_r = 0;
  m->single_r = 0;
  m->orf_r = 0;
  m->zle_r = 0;
  m->utr_r = 0;

  m->totalExons = 0;

  /* Computing the time used by every module (benchmarking): NOT USED */
  m->tSites = 0;
  m->tExons = 0;
  m->tGenes = 0;
  m->tSort = 0;
  m->tScore = 0;
  m->tBackup = 0;
  
  /* Starting the count (running time) */
  /* Real time */
  (void) time(&m->tStart);
  /* CPU time */
  clock();


  return(m);
}

/* Updating total number of sites and exons so far found in the sequence */
void updateTotals(account *m,
                  packSites* allSites,
                  packSites* allSites_r,
                  packExons* allExons,
                  packExons* allExons_r)
{
  m->starts += allSites->nStartCodons;
  m->stops += allSites->nStopCodons;
  m->acc += allSites->nAcceptorSites;
  m->don += allSites->nDonorSites;
  m->tss += allSites->nTS;
  m->tes += allSites->nTE;

  m->starts_r += allSites_r->nStartCodons;
  m->stops_r += allSites_r->nStopCodons;
  m->acc_r += allSites_r->nAcceptorSites;
  m->don_r += allSites_r->nDonorSites;
  m->tss_r += allSites_r->nTS;
  m->tes_r += allSites_r->nTE;
     
  m->first += allExons->nInitialExons;
  m->internal += allExons->nInternalExons;
  m->terminal += allExons->nTerminalExons;
  m->single += allExons->nSingles;
  m->orf += allExons->nORFs;
  m->zle += allExons->nZeroLengthExons;
  m->utr += allExons->nUtrInitialExons;
  m->utr += allExons->nUtrInitialHalfExons;
  m->utr += allExons->nUtrInternalExons;
  m->utr += allExons->nUtr5InternalHalfExons;
  m->utr += allExons->nUtr3InternalHalfExons;
  m->utr += allExons->nUtrTerminalHalfExons;
  m->utr += allExons->nUtrTerminalExons;

  m->first_r += allExons_r->nInitialExons;
  m->internal_r += allExons_r->nInternalExons;
  m->terminal_r += allExons_r->nTerminalExons;
  m->single_r += allExons_r->nSingles;  
  m->orf_r += allExons_r->nORFs;  
  m->zle_r += allExons->nZeroLengthExons;
  m->utr_r += allExons->nUtrInitialExons;
  m->utr_r += allExons->nUtrInitialHalfExons;
  m->utr_r += allExons->nUtrInternalExons;
  m->utr_r += allExons->nUtr5InternalHalfExons;
  m->utr_r += allExons->nUtr3InternalHalfExons;
  m->utr_r += allExons->nUtrTerminalHalfExons;
  m->utr_r += allExons->nUtrTerminalExons;

  m->totalExons = 
    m->first + 
    m->first_r +
    m->internal + 
    m->internal_r +
    m->terminal +
    m->terminal_r +
    m->single +
    m->single_r +
    m->orf +
    m->orf_r +
    m->zle +
    m->zle_r +
    m->utr +
    m->utr_r;
}

/* Reset acc. counters for the next input sequence */
void cleanAcc(account* m)
{
  
  /* Reset */
  m->starts = 0;
  m->stops = 0;
  m->acc = 0;
  m->don = 0;
  m->starts_r = 0;
  m->stops_r = 0;
  m->acc_r = 0;
  m->don_r = 0;

  m->first = 0;
  m->internal = 0;
  m->terminal = 0;
  m->single = 0;
  m->orf = 0;
  m->first_r = 0;
  m->internal_r = 0;
  m->terminal_r = 0;
  m->single_r = 0;
  m->orf_r = 0;

  m->totalExons = 0;
}
```
<br></p>
[Back to top](#top)
</details>

</details>

---

<details close>
<summary>BackupGenes.c</summary>
<br>
<details close>
<summary>Description</summary>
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

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BackupGenes                                                  *
*                                                                        *
*   To save best partial genes between 2 contigous fragments             *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                *
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: BackupGenes.c,v 1.11 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Maximum allowed number of sites and exons to save */
extern long MAXBACKUPSITES, MAXBACKUPEXONS;
/* The number of compatible splice classes */
extern short SPLICECLASSES;

/* Increase counters modulus a long number */
long IncrMod(long x, long Modulus)
{
  long z;
  
  z = x+1;
  if (z == Modulus)
    z = 0;
  
  return(z);
}

/* Saving exon information (features) into the dumpster */
exonGFF* backupExon(exonGFF* E, exonGFF* Prev, packDump* d)
{
  /* back-up acceptor */
  d->dumpSites[d->ndumpSites].Position = E->Acceptor->Position;
  d->dumpSites[d->ndumpSites].Score = E->Acceptor->Score;
  d->dumpSites[d->ndumpSites].ScoreAccProfile = E->Acceptor->ScoreAccProfile;
  d->dumpSites[d->ndumpSites].ScorePPT = E->Acceptor->ScorePPT;
  d->dumpSites[d->ndumpSites].ScoreBP = E->Acceptor->ScoreBP;
  d->dumpSites[d->ndumpSites].PositionBP = E->Acceptor->PositionBP;
  d->dumpSites[d->ndumpSites].PositionPPT = E->Acceptor->PositionPPT;
  d->dumpSites[d->ndumpSites].class = E->Acceptor->class;
  strcpy(d->dumpSites[d->ndumpSites].subtype,E->Acceptor->subtype);
  strcpy(d->dumpSites[d->ndumpSites].type,E->Acceptor->type);
  d->dumpExons[d->ndumpExons].Acceptor = &(d->dumpSites[d->ndumpSites]); 
  d->ndumpSites = IncrMod(d->ndumpSites, MAXBACKUPSITES);
  
  /* back-up donor */
  d->dumpSites[d->ndumpSites].Position = E->Donor->Position;
  d->dumpSites[d->ndumpSites].Score = E->Donor->Score;
  d->dumpSites[d->ndumpSites].ScoreAccProfile = E->Donor->ScoreAccProfile;
  d->dumpSites[d->ndumpSites].ScorePPT = E->Donor->ScorePPT;
  d->dumpSites[d->ndumpSites].ScoreBP = E->Donor->ScoreBP;
  d->dumpSites[d->ndumpSites].PositionBP = E->Donor->PositionBP;
  d->dumpSites[d->ndumpSites].PositionPPT = E->Donor->PositionPPT;
  d->dumpSites[d->ndumpSites].class = E->Donor->class;
  strcpy(d->dumpSites[d->ndumpSites].subtype,E->Donor->subtype);
  strcpy(d->dumpSites[d->ndumpSites].type,E->Donor->type);
  d->dumpExons[d->ndumpExons].Donor = &(d->dumpSites[d->ndumpSites]); 
  d->ndumpSites = IncrMod(d->ndumpSites, MAXBACKUPSITES);
  
  /* back-up exon properties */
  strcpy(d->dumpExons[d->ndumpExons].Type, E->Type);
  d->dumpExons[d->ndumpExons].Frame  = E->Frame;
  d->dumpExons[d->ndumpExons].Strand = E->Strand; 
  d->dumpExons[d->ndumpExons].Score  = E->Score;
  d->dumpExons[d->ndumpExons].PartialScore = E->PartialScore;
  d->dumpExons[d->ndumpExons].HSPScore = E->HSPScore;
  d->dumpExons[d->ndumpExons].R = E->R;
  d->dumpExons[d->ndumpExons].GeneScore  = E->GeneScore;
  d->dumpExons[d->ndumpExons].Remainder = E->Remainder; 
  strcpy(d->dumpExons[d->ndumpExons].Group,E->Group);
  d->dumpExons[d->ndumpExons].offset1 = E->offset1;
  d->dumpExons[d->ndumpExons].offset2 = E->offset2;
  d->dumpExons[d->ndumpExons].lValue = E->lValue;
  d->dumpExons[d->ndumpExons].rValue = E->rValue;
  d->dumpExons[d->ndumpExons].evidence = E->evidence;
  d->dumpExons[d->ndumpExons].PreviousExon = Prev;
  
  /* Returns the new exon recently created */
  return(&(d->dumpExons[d->ndumpExons]));
}

/* Saving all about a gene: exons, sites, properties */
exonGFF* backupGene(exonGFF* E, packDump* d)
{
  exonGFF* PrevExon;
  exonGFF* ResExon;

  /* Ghost exon doesn't need backup */
  if ((E->Strand == '*')) /* ||(E->Strand != '+')||(E->Strand != '-')) */
    ResExon = E; 
  else
	{
	  /* Ckeckpoint to discover if exon is already in the dumpster */
	  ResExon  = (exonGFF*) getExonDumpHash(E, d->h);
	  
	  /* New exon: save it and insert into the hash table */
	  if (ResExon == NULL)
		{
		  PrevExon = backupGene(E->PreviousExon,d);
		  ResExon = backupExon(E,PrevExon,d);


		  d->ndumpExons = IncrMod(d->ndumpExons, MAXBACKUPEXONS);
		  /* adding this exon at hash table */
		  setExonDumpHash(ResExon, d->h);       
		}
	  /* if this exon exists, finish backup gene */
	}
  return(ResExon);
}

/* It saves the information about partial genes (packGenes) */
void BackupGenes(packGenes* pg, int nclass, packDump* d)
{
  int i,j,k;

  /* 1. back-up best partial genes */
  for(i=0; i<nclass; i++)
    for(j=0; j<FRAMES; j++)
      for(k=0; k<SPLICECLASSES; k++){
	pg->Ga[i][j][k] = backupGene(pg->Ga[i][j][k], d);
      }

  /* 2. back-up optimal(partial gene) */
  pg->GOptim = backupGene(pg->GOptim, d);
}

/* It saves information about d-exons: exons needed the next iteration */
void BackupArrayD(packGenes* pg, long accSearch,
                  gparam* gp, packDump* dumpster)
{
  int i;
  long j;
  long jUpdate,jMaxdist;
  long MinDist;
  long MaxDist;
  long nBackups=0;
  short remainder;
  short donorclass;
  char mess[MAXSTRING];
  
  /* Traversing sort-by-donor array to save some genes (assembling rules) */
  /* These exons have to be beyond the point accSearch (preserve ordering) */
  for(i=0; i < gp->nclass ; i++)
    {
      /* Get data from this assembling rule */
      j = pg->je[i];
      MaxDist = gp->Md[i];
      MinDist = gp->md[i];
      
      /* 1. Update best genes using remaining exons before accSearch - md */
      while(j < pg->km[i] &&
			((pg->d[i][j]->Donor->Position + pg->d[i][j]->offset2)
			 <=
			 accSearch - MinDist))
		{
		  if (pg->d[i][j]->Strand == cFORWARD){
			remainder = pg->d[i][j]->Remainder;
			donorclass = pg->d[i][j]->Donor->class;
		  }else{
			remainder = pg->d[i][j]->Frame;
			donorclass = pg->d[i][j]->Acceptor->class;
		  }
		  
		  if (pg->d[i][j]->GeneScore > pg->Ga[i][remainder][donorclass]->GeneScore)
			pg->Ga[i][remainder][donorclass] = pg->d[i][j];
		  j++;
		}
      jUpdate = j;
      
      /* 2. Copy exons needed to recompute maximum distance requirement */
      if (MaxDist == INFI)      
		jMaxdist = jUpdate;
      else
		{
		  /* Loop back until reaching first exon out of range: acc-dMax */
		  j = jUpdate;
		  while (j>=0 && j < pg->km[i]  && 
				 ((pg->d[i][j]->Donor->Position 
				   + pg->d[i][j]->offset2)
				  >= 
				  accSearch - MaxDist))
			j--;
		  jMaxdist = (j < pg->km[i])? j+1 : j;
		}
      
      /* 3. To save the set of best genes finished in any selected d-exon */
      for(j = jMaxdist; j < pg->km[i]; j++)
		{
		  pg->d[i][j-jMaxdist] =  backupGene(pg->d[i][j], dumpster);
		  nBackups++;
		}
      pg->km[i] = pg->km[i] - jMaxdist;
      pg->je[i] = jUpdate - jMaxdist;
    }
  
  sprintf(mess,"%ld d-genes saved(%ld real exons)",
		  nBackups, dumpster->h->total);
  printMess(mess);
}

/* Reset counters and pointers for the next input sequence */
void cleanGenes(packGenes* pg, int nclass, packDump* dumpster)
{
  int aux, aux2, aux3;
/*   for(aux=0; aux<nclass; aux++) */
  for(aux=0; aux<nclass; aux++)
    {
      /* Reset sort-by-donor functions */
      pg->je[aux] = 0;
      pg->km[aux] = 0;
      
      /* Reset Ga-exons: every Ga looks at Ghost exon */
      for(aux2=0; aux2 < FRAMES; aux2++){
	for(aux3=0; aux3 < SPLICECLASSES; aux3++){
	  pg->Ga[aux][aux2][aux3] = pg->Ghost;
	}
      }
    }

  
  /* Reset Optimal Gene */
  pg->GOptim = pg->Ghost;
  
  /* Reset counters for dumpster arrays if were used before */
  if (MAXBACKUPSITES && MAXBACKUPEXONS)
	{
	  dumpster->ndumpExons = 0;
	  dumpster->ndumpSites = 0;
	}
}
```

<br></p>
[Back to top](#top)
</details>
</details>

---

<details close>
<summary>beggar.c</summary>
<br>
<details close>
<summary>Description</summary>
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

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: beggar                                                       *
*                                                                        *
*   Estimate the memory needed to run geneid (current configuration)     *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: beggar.c,v 1.7 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

extern long NUMSITES, NUMU12SITES, NUMEXONS, NUMU12EXONS, NUMU12U12EXONS, MAXBACKUPSITES, MAXBACKUPEXONS;
extern int U12;
/* Computing the memory required to execute geneid */
void beggar(long L)
{
  float memTotal;
  float memSites;
  float memExons;
  float memEvi;
  float memHSP;
  float memGC;
  float memGenes;
  float memParams;
  float memSequence;
  float memBackup;
  int numprofiles = 16;
  int spliceclasses = 1;
  if (U12){
    spliceclasses = 3;
  }
  /* packSites: +/- */
  memSites = STRANDS * (sizeof(struct s_packSites) + (4 * NUMSITES * sizeof(struct s_site)));
  
  /* packExons: +/- */
  memExons = STRANDS * (sizeof(struct s_packExons) +
						((NUMEXONS/RFIRST + NUMEXONS/RINTER +
						  NUMEXONS/RTERMI + NUMEXONS/RSINGL + NUMEXONS/RUTR) *
						 sizeof(exonGFF))
			);
  /* Sort exons */
  memExons += NUMEXONS * FSORT * sizeof(exonGFF);
  
  /* Evidences */
  memEvi = (MAXEVIDENCES * sizeof(exonGFF)) +
	(3*MAXEVIDENCES * sizeof(struct s_site));
  
  /* HSPs */
  memHSP =  sizeof(struct s_packHSP) +
	(STRANDS * FRAMES * MAXHSP * sizeof(HSP));
  
  /* G+C INFO */
  memGC = 2 * LENGTHSi * sizeof(long);
  
  /* pack Genes: ghost, Ga, d, km-jm */
  memGenes = sizeof(struct s_packGenes) +
	2 * (sizeof(exonGFF) + 2 * sizeof(struct s_site)) +
	MAXENTRY * FRAMES * spliceclasses * sizeof(exonGFF*) +
	MAXENTRY * (2 * NUMEXONS) * sizeof(exonGFF*) +
	2 * MAXENTRY * sizeof(long);
  
  /* Statistical model: profiles, Markov model, Markov tmp, exon values,  */
  /* isochores and gene model */
  memParams = (numprofiles * (sizeof(profile) + AVG_DIM * AVG_ORDER * sizeof(float))) 
	+ (6 * OLIGO_DIM * sizeof(float)) 
	+ (6 * LENGTHSi * sizeof(float)) 
	+ (4 * sizeof(paramexons));
  
  memParams += MAXISOCHORES * sizeof(gparam *);
  memParams = memParams * MAXISOCHORES;

  memParams += sizeof(dict) + 2*MAXENTRY* sizeof(int) +
	2*MAXENTRY* sizeof(long);
            
  /* Backup operations */
  memBackup = sizeof(struct s_packDump) + MAXBACKUPSITES * sizeof(struct s_site)
	+ MAXBACKUPEXONS * sizeof(exonGFF) + sizeof(struct s_dumpHash)
	+ ((MAXBACKUPEXONS / HASHFACTOR) * sizeof(dumpNode*));

  /* Sequence space */
  memSequence = L * sizeof(char);


  memTotal = 
	memSites +
	memExons +
	memEvi +
	memHSP +
	memGC +
	memGenes +
	memParams +
	memSequence +
	memBackup;

  
  /* Display numbers */
  printf("AMOUNT of MEMORY required by current geneid configuration\n");
  printf("---------------------------------------------------------\n\n");
  
  printf("Sites\t\t\t: %.2f Mb\n",(float)memSites/(float)MEGABYTE);
  printf("Exons\t\t\t: %.2f Mb\n",(float)memExons/(float)MEGABYTE);
  printf("Evidences\t\t: %.2f Mb\n",(float)memEvi/(float)MEGABYTE);
  printf("Homology\t\t: %.2f Mb\n",(float)memHSP/(float)MEGABYTE);
  printf("G+C info\t\t: %.2f Mb\n",(float)memGC/(float)MEGABYTE);
  printf("Genes\t\t\t: %.2f Mb\n",(float)memGenes/(float)MEGABYTE);
  printf("Statistical model\t: %.2f Mb\n",(float)memParams/(float)MEGABYTE);
  printf("Backup operations\t: %.2f Mb\n",(float)memBackup/(float)MEGABYTE);
  printf("Input sequence\t\t: %.2f Mb\n",(float)memSequence/(float)MEGABYTE);

  printf("---------------------------------------------------------\n\n");
  printf("TOTAL AMOUNT\t\t: %.2f Mb\n",
		 memTotal/MEGABYTE);

  exit(0);
}

```

<br></p>
[Back to top](#top)
</details>
</details>

---

<details close>
<summary>BuildAcceptor.c</summary>
<br>
<details close>
<summary>Description</summary>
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

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BuildAcceptors.c                                             *
*                                                                        *
*   Signal prediction by using a Position Weighted Array                 *
*   using branch point or Poly Pyrimidine Tract profiles, if provided    *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

#include "geneid.h"

/* Function TRANS: char -> integer such that A=0, C=1, G=2 and T/U=2 */
extern int TRANS[];

/* Maximum allowed number of generic sites */
extern long NUMSITES;
extern int UTR;
/* Additional profiles */
extern int BP;
extern int PPT;
float ComputeU2BranchProfile(char* s,
			     long positionAcc,
			     long limitRight,
			     profile* p,
			     site* splicesite)
{
  float maxScore;
  float score;
  int index;
  int Opt;
  long end;
  long i,j;
  maxScore = -INF;
  /*      char mess[MAXSTRING];  */
  i = MAX(p->order,positionAcc - p->acc_context);
  end = MIN(positionAcc - p->dist + p->dimension - p->offset,limitRight);
  end = MIN(end,positionAcc);
  Opt = MAX(0,positionAcc - p->opt_dist);
  for (;
       i + p->dimension <= end;
       i++)
    {
      /* Applying the additional profile */
      score=0.0;
      for (j=0;j < p->dimension;j++)
	{
	  /* i is the position inside the region */
	  /* 5 is used because there are A,C,G,T and N */
	  index = OligoToInt(s + i + j - p->order, p->order+1,5);
		  
	  if (index >= p->dimensionTrans)
	    score = score + -INFI;
	  else
	    score = score + p->transitionValues[j][index];
	}
	   
      score = score - p->penalty_factor * (((float)(abs(i + p->offset -Opt))/((float)(p->acc_context - p->offset - p->opt_dist)))*((float)(abs(i + p->offset
																			     -Opt))/((float)(p->acc_context - p->offset - p->opt_dist)))); 
      score = p->afactor + (p->bfactor * score);
      if ((score >= maxScore)&&(score > p->cutoff)){
	maxScore = score;
	splicesite->PositionBP = i + p->offset - positionAcc;
      }
    }
  
  /* Cutoff for BranchPoint and PPtracts are useless */
/*   if (maxScore < p->cutoff) */
/*   	maxScore = 0.0; */

  return maxScore;
}


float ComputeU2PPTProfile(char* s,
			  long positionAcc,
			  long limitRight,
			  profile* p,
			  site* splicesite)
{
  float maxScore;
  float score;
  int index;
  long end;
  long i,j;

    
  maxScore = -INF;

  i = MAX(p->order,positionAcc - p->dist - p->dimension);
  end = MIN(positionAcc,limitRight);
  for (;
       i + p->dimension <= end;
       i++)
    {
      /* Applying the additional profile */
      score=0.0;
      for (j=0;j < p->dimension;j++)
	{
	  /* i is the position inside the region */
	  /* 5 is used because there are A,C,G,T and N */
	  index = OligoToInt(s + i + j - p->order, p->order+1,5);
		  
	  if (index >= p->dimensionTrans)
	    score = score + -INFI;
	  else
	    score = score + p->transitionValues[j][index];
	}
	  
      if ((score >= maxScore)&&(score > p->cutoff)){
	maxScore = score;
	splicesite->PositionPPT = i + p->offset - positionAcc;
      }
    }
  
  /* Cutoff for BranchPoint and PPtracts are useless */
/*   if (maxScore < p->cutoff) */
/*   	maxScore = 0.0; */

  return maxScore;
}

/* Search for acceptor splice sites, using additional profiles */
long  BuildAcceptors(char* s,
		     short class,
		     char* type,
		     char* subtype,
		     profile* p,
		     profile* ppt,
		     profile* bp,
		     site* st, 
		     long l1, 
		     long l2,
		     long ns,
		     long nsites,
		     int Strand,
		     packExternalInformation* external) 
{ 
  int i,j;
  char* sOriginal;
  float score;
  float scoreBP;
  float scorePPT;
  float scoreAcc;
  /*   long ns,is; */
  long is;
  long left,right;
  int index;
  float cutoff;
  /* Final number of predicted signals (that type) */
  /*   ns = 0; */

  /* Back-up the origin of the sequence */
  sOriginal = s;

  cutoff = p->cutoff; /* For U2 acceptors, we currently use cutoff given in param file*/
  
  
  /* 1. Searching sites between beginning of the sequence and p->offset */
  if (!l1)
    {
      for (is = 0; is < (p->offset)  && (ns<NUMSITES); is++)
	{
	  score=0.0;
	  /* Applying part of the profile */
	  for (i=p->offset-is, j=0; i < p->dimension; i++,j++) 
	    {
	      /* i is the position inside the region */
	      index = OligoToInt(s+j, p->order+1,5);
			  
	      if (index >= p->dimensionTrans)
		score = score + -INFI;
	      else
		score = score + p->transitionValues[i][index];
	    }

	  scorePPT = 0.0;
	  scoreBP = 0.0;
	  scoreAcc = 0.0;
	  if (score >= cutoff){
	    /* Using additional profiles */
	    if (PPT)
	      scorePPT = ComputeU2PPTProfile(sOriginal,p->offset-is,l2,ppt,&st[ns]);
		
	    if (BP)
	      scoreBP = ComputeU2BranchProfile(sOriginal,p->offset-is,l2,bp,&st[ns]);
	    
	    /* For the time being, we will not use the BP or PPT scores */
	    /* if (scoreBP > 0){score = score + scoreBP;} */ /* + scorePPT */
	    scoreAcc = score;
	    score = score + scoreBP;
	    score = p->afactor + (p->bfactor * score); 
	    if(UTR){
	      score = score + PeakEdgeScore(is + p->order,Strand,external,l1,l2,6);
	    }
	    /* Acceptor core is used as a global cutoff */
	    
	    if (score >= p->cutoff) 
	      {
		st[ns].Position = is + p->order;
		st[ns].ScoreBP = scoreBP;
		st[ns].ScorePPT = scorePPT;
		st[ns].ScoreAccProfile = scoreAcc;
		st[ns].Score = score;
		st[ns].class= class;
		strcpy(st[ns].type,type);
		strcpy(st[ns].subtype,subtype);
		ns++;
	      }
	  }
	}
    }
  
  /* 2. Normal processing: predicting using the whole profile */
  /* left and right are the true boundaries of prediction */
  left  = MAX(0+p->order, l1 - p->offset); 
  right = l2 - p->offset;
  s += left;
  is = 0;     
  /* Case A: Using Markov chain with order 0: PWM */
  if (p->order == 0)
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension -1) && (is < right- left + 1) && (ns<NUMSITES))
	{ 
	  /* is = 0..right */
	  score=0.0;
	  for (i=0;i<p->dimension;i++)
	    {
	      /* i is the position inside the region */
	      index = TRANS[(int)(*(s + i))];
	      if (index >= p->dimensionTrans)
		score = score + -INFI;
	      else
		score = score + p->transitionValues[i][index];
	    }
		  
	  scorePPT = 0.0;
	  scoreBP = 0.0;
	  scoreAcc = 0.0;
	  if (score >= cutoff){
	    /* Using additional profiles */
	    if (PPT)
	      scorePPT = ComputeU2PPTProfile(sOriginal,left + is + p->offset,l2,ppt,&st[ns]);
	    if (BP)
	      scoreBP = ComputeU2BranchProfile(sOriginal,left + is + p->offset,l2,bp,&st[ns]);
		  
	    /* if (scoreBP > 0){score = score + scoreBP;} */ /* + scorePPT */
	    scoreAcc = score;
	    score = score + scoreBP;
	    score = p->afactor + (p->bfactor * score); 
	    if(UTR){
	      score = score + PeakEdgeScore(left + is + p->offset,Strand,external,l1,l2,6);
	    }
	    if (score >= p->cutoff) 
	      {
		st[ns].Position = left + is + p->offset;
		st[ns].ScoreBP = scoreBP;
		st[ns].ScorePPT = scorePPT;
		st[ns].class= class;
		st[ns].ScoreAccProfile = scoreAcc;
		st[ns].Score = score;
		strcpy(st[ns].type,type);
		strcpy(st[ns].subtype,subtype);
		ns++;
	      }
	  }
	  is++;
	  s++;
	}
    }
  /* case B: Using Markov chain with order 1: dinucleotides */
  else if (p->order == 1)
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension -1) && (is < right- left + 1) && (ns<NUMSITES))
	{ 
	  /* is = 0..right */
	  score=0.0;
	  for (i=0;i<p->dimension;i++)
	    {
	      /* i is the position inside the region */
	      index = 5*TRANS[(int)(*(s + i -1))] + TRANS[(int)(*(s + i))];
	      if (index >= p->dimensionTrans)
		score = score + -INFI;
	      else
		score = score + p->transitionValues[i][index];
	    }
		  
	  scorePPT = 0.0;
	  scoreBP = 0.0;
	  scoreAcc = 0.0;
	  if (score >= cutoff){
	    /* Using additional profiles */
	    if (PPT)
	      scorePPT = ComputeU2PPTProfile(sOriginal,left + is + p->offset,l2,ppt,&st[ns]);
				
	    if (BP)
	      scoreBP = ComputeU2BranchProfile(sOriginal,left + is + p->offset,l2,bp,&st[ns]);
		  
	    /* if (scoreBP > 0){score = score + scoreBP;} */ /* + scorePPT */
	    scoreAcc = score;
	    score = score + scoreBP;
	    score = p->afactor + (p->bfactor * score); 
	    if(UTR){
	      score = score + PeakEdgeScore(left + is + p->offset,Strand,external,l1,l2,6);
	    } 

	    if (score >= p->cutoff) 
	      {
		st[ns].Position = left + is + p->offset;
		st[ns].ScoreBP = scoreBP;
		st[ns].ScorePPT = scorePPT;
		st[ns].ScoreAccProfile = scoreAcc;
		st[ns].Score = score;
		st[ns].class= class;
		strcpy(st[ns].type,type);
		strcpy(st[ns].subtype,subtype);
		ns++;
	      }
	  }
	  is++;
	  s++;
	}
    }
  /* case C: Using Markov chain with order > 1 */
  else
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension -1) && (is < right- left + 1) && (ns<NUMSITES))
	{ 
	  /* is = 0..right */
	  score=0.0;
	  for (i=0;i<p->dimension;i++)
	    {
	      /* i is the position inside the region */
	      /* 5 is used because there are A,C,G,T and N */
	      index = OligoToInt(s + i - p->order, p->order+1,5);

	      if (index >= p->dimensionTrans)
		score = score + -INFI;
	      else
		score = score + p->transitionValues[i][index];
	    }
		  
	  scorePPT = 0.0;
	  scoreBP = 0.0;
	  scoreAcc = 0.0;
	  if (score >= cutoff){
	    /* Using additional profiles */
	    if (PPT)
	      scorePPT = ComputeU2PPTProfile(sOriginal,left + is + p->offset,l2,ppt,&st[ns]);
			
	    if (BP)
	      scoreBP = ComputeU2BranchProfile(sOriginal,left + is + p->offset,l2,bp,&st[ns]);
		  
	    /* if (scoreBP > 0){score = score + scoreBP;} */ /* + scorePPT */
	    scoreAcc = score;
	    score = score + scoreBP;
	    score = p->afactor + (p->bfactor * score); 
	    if(UTR){
	      score = score + PeakEdgeScore(left + is + p->offset,Strand,external,l1,l2,6);
	    } 

	    if (score >= p->cutoff) 
	      {
		st[ns].Position = left + is + p->offset;
		st[ns].ScoreBP = scoreBP;
		st[ns].ScorePPT = scorePPT;
		st[ns].ScoreAccProfile = scoreAcc;
		st[ns].Score = score;
		st[ns].class= class;
		strcpy(st[ns].type,type);
		strcpy(st[ns].subtype,subtype);
		ns++;
	      }
	  }
	  is++;
	  s++;
	}
    }
  if (ns >= nsites)
    printError("Too many predicted sites: decrease RSITES parameter");
  
  return(ns);   
}
```

<br></p>
[Back to top](#top)
</details>
</details>

---

<details close>
<summary>BuildInitialExons.c</summary>
<br>
<details close>
<summary>Description</summary>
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

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BuildInitialExons                                            *
*                                                                        *
*   From start/stop codons and donor sites, to build initial exons       *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: BuildInitialExons.c,v 1.10 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Maximum allowed number of generic exons (divided by RFIRST) */
/* Sequence is used to save information to prevent Stop codons in frame */
/* extern long NUMEXONS; */
extern long MAXBACKUPSITES;

long BuildInitialExons(site *Start, long nStarts, 
                       site *Donor, long nDonors,
                       site *Stop, long nStops,
                       int MaxDonors,
					   char* ExonType,
					   char* Sequence,
                       exonGFF *Exon,long nexons) 
{
  /* Best exons built by using the current start codon */
  exonGFF *LocalExon;
  int nLocalExons, LowestLocalExon;
  float LowestLocalScore;
  
  /* Maximum allowed number of predicted initial exons per fragment */
  long HowMany;
  
  int Frame;
  long i, j, js, k, ks;
  int l;
  
  /* Final number of predicted initial exons */
  long nExon;
  
  
  /* Allocating space for exons built by using the current start codon */
  /* MaxDonors is the maximum allowed number of exons with this signal */
  if ((LocalExon = (exonGFF*) calloc(MaxDonors,sizeof(exonGFF))) == NULL)
    printError("Not enough memory: local first exons"); 
  
  /* Main loop, forall start codon looking for donor sites... */
  /* ...until the first stop codon in frame is reached */
  HowMany = (MAXBACKUPSITES)? (long)(nexons/RFIRST): nexons;
  for (i = 0, j = 0, k = 0, nExon = 0;
       (nExon < HowMany) && (i < nStarts); i++)
	{ 
	  /* Reset the best local exons array */
	  nLocalExons = 0;
	  LowestLocalScore = INF;
	  LowestLocalExon = 0;
	  
	  /* Computing the frame to look for the first stop in frame */
	  Frame = (Start+i)->Position % 3;
	  
	  /* Skip previous Stops to current Start */
	  while (((Stop+j)->Position+1 < (Start+i)->Position) && (j < nStops))
		j++;
	  
	  /* Save counter j for the next iteration */
	  js=j;
	  
	  /* Finding first Stop in Frame with current Start */
	  while ((((Stop+js)->Position+1) % 3 != Frame) && (js < nStops))
		js++;
	  
	  /* Skip previous Donors to current Start */
	  while (((Donor+k)->Position < (Start+i)->Position+2) && (k < nDonors))
		k++;
	  
	  /* Save counter k for the next iteration */
	  ks=k;
	  
	  /* a) Every Donor between Start and that Stop defines an initial exon */
	  /* b) If not any Stop in frame after current Start: every donor is OK */
	  while ((js == nStops || (Donor+ks)->Position < (Stop+js)->Position + 1 + 2)
		 && (ks < nDonors)) /* && ((Donor+ks)->Position > (Start+i)->Position+2)*/
		{
		  /* a. There is room to save this new exon */
		  if (nLocalExons < MaxDonors) 
			{
			  (LocalExon+nLocalExons)->Acceptor=(Start+i);
			  (LocalExon+nLocalExons)->Donor=(Donor+ks);
			  
			  /* Updating the worst exon pointer */
			  if ((Donor+ks)->Score < LowestLocalScore)
				{
				  LowestLocalScore = (Donor+ks)->Score;
				  LowestLocalExon = nLocalExons;
				}
			  nLocalExons++;
			}
		  else 
			{
			  /* b. Keep only the top scoring MaxDonors */
			  if ((Donor+ks)->Score > LowestLocalScore)
				{
				  /* Extract the worst exon and input the new exon */
				  for (l=LowestLocalExon;l<nLocalExons-1;l++)
					LocalExon[l]=LocalExon[l+1];
				  
				  (LocalExon+nLocalExons-1)->Acceptor=(Start+i);
				  (LocalExon+nLocalExons-1)->Donor=(Donor+ks);
				  
				  /* Updating the worst exon pointer */
				  LowestLocalExon = 0;
				  LowestLocalScore = (LocalExon+0)->Donor->Score;
				  for (l=1;l<nLocalExons;l++)
					if ((LocalExon+l)->Donor->Score < LowestLocalScore) 
					  {
						LowestLocalScore = (LocalExon+l)->Donor->Score;
						LowestLocalExon = l;
					  }
				} /* end if */
			} /* end else */
		  
		  /* Next donor between current start and stop in frame */
		  ks++;
		} /* end while */
	  
	  /* Save the best exons beginning by the current start */
	  for (l=0;(l<nLocalExons) && (nExon<HowMany);l++) 
		{
		  Exon[nExon] = LocalExon[l];
		  (Exon+nExon)->Frame = 0;
		  (Exon+nExon)->Remainder = ((Exon+nExon)->Donor->Position -
									 (Exon+nExon)->Acceptor->Position + 1 ) % 3;
		  (Exon+nExon)->Remainder = (3 - (Exon+nExon)->Remainder) % 3; 
         /* Assign Type according to donor subtype */
		 strcpy((Exon+nExon)->Type,ExonType);
         strcpy((Exon+nExon)->Group,NOGROUP);
         (Exon+nExon)->evidence = 0;

		 /* Store info to prevent building stops in frame */
		 ComputeStopInfo((Exon+nExon),Sequence);

         nExon++;
		}
	}
  
  if (nExon >= HowMany)
	printError("Too many initial exons: decrease RFIRST parameter");
  
  free(LocalExon);
  
  return(nExon);
}
```

<br></p>
[Back to top](#top)
</details>
</details>

---

<details close>
<summary>BuildInternalExons.c</summary>
<br>
<details close>
<summary>Description</summary>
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

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BuildInternalExons                                           *
*                                                                        *
*   From acceptor/donor sites and stop codons, to build internal exons   *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: BuildInternalExons.c,v 1.11 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Sequence is used to save information to prevent Stop codons in frame */
/* Maximum allowed number of generic exons (divided by RINTER) */
/* extern long NUMEXONS; */
extern long MAXBACKUPSITES;
extern int RSS;

long BuildInternalExons(site *Acceptor, long nAcceptors, 
                        site *Donor, long nDonors,
                        site *Stop, long nStops,
                        int MaxDonors,
			char* ExonType,
			char* Sequence,
                        exonGFF* Exon, long nexons)
{
  /* Best exons built using the current Acceptor and frame availability */
  struct iexon
  {
    site *Acceptor;
    site *Donor;
    int Frame[FRAMES];
  } *LocalExon; 
  int nLocalExons, LowestLocalExon;
  float LowestLocalScore;
  
  /* Boolean array of windows: closed or opened */ 
  int Frame[FRAMES];
  
  long i, j, js, k, ks;
  int f, l, ll;
  
  /* Maximum allowed number of predicted internal exons per fragment */
  long HowMany;
  
  /* Final number of predicted internal exons */
  long nExon;
  
  /* Allocating space for exons built by using the current Acceptor */
  /* MaxDonors is the maximum allowed number of exons with this signal */
  if ((LocalExon =
       (struct iexon *) calloc(MaxDonors,sizeof(struct iexon))) == NULL)
    printError("Not enough memory: local initial exons"); 
  
  /* Main loop, forall Acceptor looking for donor sites... */
  /* ...until 3 windows are closed due to 3 stop codons */
  HowMany = (MAXBACKUPSITES)? (long)(nexons/RINTER): nexons;
  
  
  for (i=0, j=0, k=0, nExon = 0;
       (i < nAcceptors) && (nExon<HowMany); i++)
    {
      /* Open the 3 windows */
      for (f=0;f<FRAMES;f++) 
	Frame[f]=1;

      /* Reset the best local exons array */
      nLocalExons = 0;
      LowestLocalScore = INF;
      LowestLocalExon = 0;

      /* Skip previous Stops to current Acceptor */
      while ((j < nStops) && ((Stop+j)->Position+1 < (Acceptor+i)->Position))
	j++;
	  
      /* Save counter j for the next iteration */
      js=j;
      
      /* Skip previous Donors to current Acceptor plus minimum exon length */
      /* Minimal length: EXONLENGTH */
      while ((k < nDonors) && ((Donor+k)->Position < (Acceptor+i)->Position + EXONLENGTH))
	k++;
	  
      /* Save counter k for the next iteration */
      ks=k;
      
      /* A. While there are opened frames, look for next Stop to close them */
      /* Donors between Acceptor and current Stop define internal exons */
      while ((js < nStops) && (Frame[0]==1 || Frame[1]==1 || Frame[2]==1))
	{
	  /* If this window is still opened... */
	  if ((Frame[f=((Stop+js)->Position - (Acceptor+i)->Position + 1) % 3]))
	    {
	      /* Donors between Acceptor and Stop defines internal exons */
	      while (((Donor+ks)->Position < (Stop+js)->Position + 1 + 2)
		     && (ks < nDonors)) /*&&((Donor+ks)->Position > (Acceptor+i)->Position + EXONLENGTH)*/
		{
		  /* a. There is room to save this new exon */
		  if (nLocalExons < MaxDonors)
		    {
		      (LocalExon+nLocalExons)->Acceptor=(Acceptor+i);
		      (LocalExon+nLocalExons)->Donor=(Donor+ks);
					  
		      /* Saving the exon in the opened frames */
		      for (ll=0;ll<FRAMES;ll++)
			(LocalExon+nLocalExons)->Frame[ll]=Frame[ll];
					  
		      /* Updating the worst exon pointer */
		      if ((Donor+ks)->Score < LowestLocalScore)
                        {
                          LowestLocalScore = (Donor+ks)->Score;
                          LowestLocalExon = nLocalExons;
                        }
		      nLocalExons++;
		    }
		  else
		    {
		      /* b. Keep only the top scoring MaxDonors */
		      if ((Donor+ks)->Score >= LowestLocalScore)
			{
			  /* Extract the worst exon and input the new exon */
			  for (l=LowestLocalExon;l<nLocalExons-1;l++)
			    LocalExon[l]=LocalExon[l+1];
			  (LocalExon+nLocalExons-1)->Acceptor=(Acceptor+i);
			  (LocalExon+nLocalExons-1)->Donor=(Donor+ks);
						  
			  /* Saving the exon in the opened frames */
			  for (ll=0;ll<FRAMES;ll++)
			    (LocalExon+nLocalExons-1)->Frame[ll]=Frame[ll];
						  
			  /* Updating the worst exon pointer */ 
			  LowestLocalExon = 0;
			  LowestLocalScore = (LocalExon+0)->Donor->Score;
			  for (l=1;l<nLocalExons;l++)
			    if ((LocalExon+l)->Donor->Score < LowestLocalScore)
			      {
				LowestLocalScore = (LocalExon+l)->Donor->Score;
				LowestLocalExon = l;
			      }
			} /* end if */
		    } /* end else */
		  /* Next donor */
		  ks++;
		} /* while there are donors left */
			  
	      /* Close the window corresponding to the Stop found */
	      Frame[f]=0;
	    } /* If this window was still opened... */
	  /* Next Stop */
	  js++;
	} /* end while-frames opened scan stops */
	  
	  /* B. EXTRA: Stop list finished but there are frames still opened... */
      if ((js == nStops) && (Frame[0]==1 || Frame[1]==1 || Frame[2]==1))
	{
	  /* if any frame is opened and there are not more stops left */
	  /* then every donor forms an internal exon with the Acceptor */
	  while ((ks < nDonors)) /*&&((Donor+ks)->Position > (Acceptor+i)->Position + EXONLENGTH)*/
	    {
	      /* a. There is room to save this new exon */
	      if (nLocalExons < MaxDonors)
		{
		  (LocalExon+nLocalExons)->Acceptor=(Acceptor+i);
		  (LocalExon+nLocalExons)->Donor=(Donor+ks);
				  
		  /* Saving the exon in the opened frames */
		  for (ll=0;ll<FRAMES;ll++)
		    (LocalExon+nLocalExons)->Frame[ll]=Frame[ll];
				  
		  /* Updating the worst exon pointer */
		  if ((Donor+ks)->Score < LowestLocalScore)
		    {
		      LowestLocalScore = (Donor+ks)->Score;
		      LowestLocalExon = nLocalExons;
		    }
		  nLocalExons++;
		}
	      else
		{
		  /* b. Keep only the top scoring MaxDonors */
		  if ((Donor+ks)->Score >= LowestLocalScore)
		    {
		      /* Extract the worst exon and input the new exon */
		      for (l=LowestLocalExon;l<nLocalExons-1;l++)
			LocalExon[l]=LocalExon[l+1];
		      (LocalExon+nLocalExons-1)->Acceptor=(Acceptor+i);
		      (LocalExon+nLocalExons-1)->Donor=(Donor+ks);
					  
		      /* Saving the exon in the opened frames */
		      for (ll=0;ll<FRAMES;ll++)
			(LocalExon+nLocalExons-1)->Frame[ll]=Frame[ll];
					  
		      /* Updating the worst exon pointer */
		      LowestLocalExon = 0;
		      LowestLocalScore = (LocalExon+0)->Donor->Score;
					  
		      for (l=1;l<nLocalExons;l++)
			if ((LocalExon+l)->Donor->Score < LowestLocalScore)
			  {
			    LowestLocalScore = (LocalExon+l)->Donor->Score;
			    LowestLocalExon = l;
			  }
		    } /* end if */
		}/* end else */  
	      /* Next donor */
	      ks++;
	    } /* while there are donors... */
	}/* end if EXTRA */
	  
      /* Save predicted exons for the current Acceptor site */
      for (l=0;(l<nLocalExons) && (nExon<HowMany);l++) 
	{
	  /* There are exons in every frame */
	  for (ll=0;(ll<FRAMES) && (nExon < HowMany);ll++)
	    if ((LocalExon+l)->Frame[ll]) 
	      {
		/* Frame was opened then */
		(Exon+nExon)->Acceptor = (LocalExon+l)->Acceptor;
		(Exon+nExon)->Donor = (LocalExon+l)->Donor;
		(Exon+nExon)->Frame = ll;
		(Exon+nExon)->Remainder = ((Exon+nExon)->Donor->Position -
					   ((Exon+nExon)->Acceptor->Position +
					    (Exon+nExon)->Frame)+ 1 ) % 3;
		(Exon+nExon)->Remainder = (3 - (Exon+nExon)->Remainder) % 3;
		strcpy((Exon+nExon)->Type,ExonType);
		strcpy((Exon+nExon)->Group,NOGROUP);
		(Exon+nExon)->evidence = 0;
				
		/* Save info (frame/remainder bases to avoid stops in frame */
		if(!RSS){
		  ComputeStopInfo((Exon+nExon),Sequence);
		} else {
		  if ((Exon+nExon)->Donor->Position == (Exon+nExon)->Acceptor->Position - 1){
		    (Exon+nExon)->rValue = 0;
		    (Exon+nExon)->lValue = 0;
		  }
		}
		nExon++;
	      }
	}
    }
  
  if (nExon >= HowMany)
    printError("Too many internal exons: decrease RINTER parameter");
  
  free(LocalExon);
  
  return(nExon);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>BuildORFs.c</summary>
<br>
<details close>
<summary>Description</summary>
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

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BuildORFs                                                    *
*                                                                        *
*   From start and stop codons, to build ORFs                            *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: BuildORFs.c,v 1.5 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Maximum allowed number of generic exons (divided by RSINGL) */
extern long NUMEXONS;
extern long MAXBACKUPSITES;

long BuildORFs(site *Start, long nStarts, 
               site *Stop, long nStops,
               long cutPoint, char* Sequence,
               exonGFF *Exon) 
{
  int Frame;
  long i, j, js;
  
  /* Maximum allowed number of ORFs per fragment */     
  long HowMany;
  
  /* Final number of predicted ORFs */
  long nSingles;
  
  /* Main loop, for each Start codon searching the first Stop in frame */
  HowMany=(MAXBACKUPSITES)? (long)(NUMEXONS/RSINGL): NUMEXONS;
  for (i=0, j=0, nSingles=0;
	   (i < nStarts) && (j<nStops) && (nSingles<HowMany);
	   i++)
    {
      Frame = ((Start+i)->Position + 1) % 3;
	  
      /* Skip previous Stops to Start */
      while ( (j < nStops) && (((Stop+j)->Position+1) <= (Start+i)->Position+1))
		j++;
	  
      /* Save counter j for the next iteration */
      js=j;
	  
      /* Skip Stops not in frame with the current Start */
      while ((js < nStops) && (((Stop+js)->Position+1) % 3 != Frame))
		js++;
	  
      /* CutPoint: to preserve sorted exons between fragments */
      if (js < nStops && (Stop+js)->Position >= cutPoint)
		{
		  /* LENGTH rule about ORFs */
		  if ( ((Stop+js)->Position + LENGTHCODON - (Start+i)->Position + 1)
			   >= 
			   ORFLENGTH)
			{
			  (Exon + nSingles)->Acceptor = (Start+i);
			  (Exon + nSingles)->Donor = (Stop+js);
			  (Exon + nSingles)->Frame = 0;
			  (Exon + nSingles)->Remainder = 0;
			  strcpy((Exon + nSingles)->Type,"ORF");
			  strcpy((Exon + nSingles)->Group,NOGROUP);
			  (Exon + nSingles)->evidence = 0;

			  /* Store info about frame and remainder nucleotides to avoid building stops in frame */
			  ComputeStopInfo((Exon+nSingles),Sequence);
		 
			  nSingles++;
			}
		}
    }
  
  if (nSingles >= HowMany)
	printError("Too many ORF exons: decrease RSINGL parameter");
  
  return(nSingles);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>BuildSingles.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Single genes construction: single gene exons are DNA regions beginning
in one start codon (ATG) and finishing in a stop codon in frame
(TGA/TAG/TAA), not including any other previous stop codon in frame.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long BuildSingles(site *Start, long nStarts, 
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
to build the single gene. The CutPoint value is necessary to keep the order
between the set of exons predicted on one fragment and the set predicted on
the next one. SINGLEGENELENGTH value checks the minimal length of a single
gene. The output list of exons is sorted by Start codon position.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BuildSingles                                                 *
*                                                                        *
*   From start and stop codons, to build single gene exons               *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: BuildSingles.c,v 1.6 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Maximum allowed number of generic exons (divided by RSINGL) */
extern long NUMEXONS;
extern long MAXBACKUPSITES;

long BuildSingles(site *Start, long nStarts, 
                  site *Stop, long nStops,
                  long cutPoint, 
				  char* Sequence,
                  exonGFF *Exon) 
{
  /* Maximum allowed number of predicted single gene exons per fragment */
  long HowMany;
  
  int Frame;
  long i, j, js;
  
  /* Final number of predicted single genes exons */
  long nSingles;
  
  /* Main loop, for each Start codon searching the first Stop in frame */
  HowMany = (MAXBACKUPSITES)? (long)(NUMEXONS/RSINGL) : NUMEXONS;
  for (i=0, j=0, nSingles=0;
	   (i < nStarts) && (j<nStops) && (nSingles< HowMany);
	   i++)
    {
      Frame = (Start+i)->Position % 3;
	  
      /* Skip previous Stops to Start */
      while ( (j < nStops) && (((Stop+j)->Position+1) < (Start+i)->Position))
        j++;
	  
      /* Save counter j for the next iteration */
      js=j;
	  
      /* Skip Stops not in frame with the current Start */
      while ((js < nStops) && (((Stop+js)->Position+1) % 3 != Frame))
        js++;
	  
      /* CutPoint: to preserve sorted exons between fragments */
      if (js < nStops && (Stop+js)->Position >= cutPoint)
		{
		  /* LENGTH rule about Single Genes */
		  if ( ((Stop+js)->Position + LENGTHCODON - (Start+i)->Position + 1)
			   >= SINGLEGENELENGTH)
			{
			  (Exon + nSingles)->Acceptor = (Start+i);
			  (Exon + nSingles)->Donor = (Stop+js);
			  (Exon + nSingles)->Frame = 0;
			  (Exon + nSingles)->Remainder = 0;
			  strcpy((Exon + nSingles)->Type,"Single");
			  strcpy((Exon + nSingles)->Group,NOGROUP);
			  (Exon + nSingles)->evidence = 0;
			  
			  nSingles++;
			}
		}
    }
  
  if (nSingles >= HowMany)
	printError("Too many single gene exons: decrease RSINGL parameter");
  
  return(nSingles);
}

```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

--- 

<details close>
<summary>BuildSort.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Given one exon, the main goal is to find the best gene finished in that
exon (dynamic programming), looking for every exon which may be placed before
it, according to the assembling rules expressed
in the gene model, and selecting the best one (higher gene
score). Given a rule or gene class, the set of exons that may be used
at the left part of the rule are stored, sorted by donor (right) position,
in the d-array structure (plus extra array of counters). This module sorts
by donor the input exons according to every class rules and the type of exons.
As the set of input exons were initially ordered by acceptor, donor
re-arrangements are very similar and preserves quite well the original order.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void BuildSort(dict* D,
               int nc[],
               int ne[],
               int UC[][MAXENTRY],
               int DE[][MAXENTRY],
               int nclass,
               long km[],
               exonGFF* **d,
               exonGFF* E,
               long nexons)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Essentially, for every exon and the set of available rules or classes (in which
its type is at the left part): to insert into the sorting function by
running the sorting algorithm by insertion.
<font color="red">(Note: As input exons are sorted by acceptor
and this order is partially maintained in the arrangement by
donor, there will be many simple insertion operations and few operations
of shifting in the d-arrays (linear time cost)).</font>
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BuildSort                                                    *
*                                                                        *
*   Sorting exons by donor position according to every class properties  *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: BuildSort.c,v 1.6 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Sort exons by donor site (for every GM rule): genamic requirement */
void BuildSort(dict *D,
               int nc[],
               int ne[],
               int UC[][MAXENTRY],
               int DE[][MAXENTRY],
               int nclass,
               long km[],
               exonGFF* **d,
               exonGFF *E,
               long nexons)
{
  long i,k;
  int j;
  int type;
  int class;
  char aux[MAXTYPE];
  char mess[MAXSTRING];
  /* Every exon will be classified into some sorting function (d) */
  /* Input exons are sorted by acceptor (left position) */
  for(i=0; i < nexons; i++)
    {
      aux[0]='\0';
      strcpy (aux, (E+i)->Type);
      strcat (aux, &((E+i)->Strand));
      
      /* What's the type of exon? "Type+Strand" */
      type = getkeyDict(D,aux);
      
      /* Checking and getting exon type (dictionary) */
      if (type != NOTFOUND)
	{
	  /* Exon may belong to some upstream compatible classes (UC) */
	  for(j=0; j < nc[type]; j++)
	    {
	      class = UC[type][j];
	      k = km[class]-1;
			  
	      /* Screening the exons sorted before: sorting by insertion */
	      while (k>=0 && (((E+i)->Donor->Position + (E+i)->offset2) 
			      < 
			      (d[class][k]->Donor->Position 
			       + d[class][k]->offset2)))  
		{
		  /* Shifting down previous exons */
		  d[class][k+1] = d[class][k];
		  k--;
		}
	      /* Insert new exon before the previously shifted exons */
	      d[class][k+1] = (E+i);
	      km[class]++;
	    }
	}else{ /* end if type found */
	sprintf(mess,"type %s(%d) not found",aux,type);
	printMess(mess);
      }
    } /* end forall exons */
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>BuildTerminalExons.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Terminal exon construction: terminal exons are DNA regions beginning
in one acceptor site (AG) and finishing in a stop codon in frame
(TGA/TAG/TAA), not including any other previous stop codon in frame.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long BuildTerminalExons (site *Acceptor, long nAcceptors, 
                         site *Stop, long nStops,
                         long LengthSequence,
                         exonGFF* Exon,
                         long cutPoint)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Every list of signals is sorted by position due to the signal prediction
process. For every acceptor codon there are three possible exons to build
depending on the corresponding stop in frame exists. The CutPoint value
is necessary to keep the order between the set of exons predicted on one
fragment and the set predicted on the next one. The output list of exons is
sorted by Acceptor site position.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: BuildTerminalExons                                           *
*                                                                        *
*   From acceptor sites and stop codons, to build initial exons          *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: BuildTerminalExons.c,v 1.9 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Maximum allowed number of generic exons (divided by RTERMI) */
/* Sequence is used to save information to prevent Stop codons in frame */
/* extern long NUMEXONS; */
extern long MAXBACKUPSITES;

long BuildTerminalExons (site *Acceptor, long nAcceptors, 
                         site *Stop, long nStops,
                         long LengthSequence,
                         long cutPoint,
						 char* ExonType,
						 char* Sequence,
						 exonGFF* Exon, long nexons)
{
  int Frame[FRAMES];
  long i, f, j, js;
/*   char mess[MAXSTRING]; */
  /* Final number of predicted terminal exons */
  long nExon;
  
  /* Maximum allowed number of predicted initial exons per fragment */
  long HowMany;
  
  
  /* Main loop: forall Acceptor, first Stop in every Frame defines an exon */
  /* There are therefore, 3 terminal exons starting by this Acceptor */
  HowMany = (MAXBACKUPSITES)? (long)(nexons/RTERMI): nexons;
  
  for (i=0, j=0, js=0, nExon=0;
       (i<nAcceptors) && (nExon<HowMany);
       i++)
    {
      /* Open the 3 frames for current Acceptor */
      for (f=0;f<FRAMES;f++)
		Frame[f]=1;
	  
      /* Skip previous Stops to current Acceptor */
      while (((Stop+j)->Position+1 < (Acceptor+i)->Position) && (j < nStops))
		j++;
	  
      /* Save counter j for the next iteration */
      js=j;
      
      /* Use current Stops if its frame is still opened */
      while ((Frame[0]==1 || Frame[1]==1 || Frame[2]==1)
			 && (js < nStops)
			 && (nExon<HowMany))
		{
		  if (Frame[f=((Stop+js)->Position - (Acceptor+i)->Position + 1) % 3])
			{
			  /* Save the new exon for the current couple (Acceptor,Stop) */
			  /* CutPoint: to preserve sorted exons between fragments */
			  if ((Stop+js)->Position >= (Acceptor+i)->Position 
			      &&(Stop+js)->Position >= cutPoint
			      )
				{
				  
				  (Exon+nExon)->Acceptor=(Acceptor+i);
				  (Exon+nExon)->Donor=(Stop+js);
				  (Exon+nExon)->Frame = f;
				  (Exon+nExon)->Remainder = 0; 
				  /* Assign Type according to acceptor subtype */
				  strcpy((Exon+nExon)->Type,ExonType);
				  strcpy((Exon+nExon)->Group,NOGROUP);
				  (Exon+nExon)->evidence = 0;

				  /* Store info about frame and remainder nucleotides to avoid building stops in frame */
				  ComputeStopInfo((Exon+nExon),Sequence);
				  nExon++;
				}
			  /* Close this frame */
			  Frame[f]=0;
			} 
		  js++;
		} /* next stop */     
    } /* next acceptor */   
  
  if (nExon >= HowMany)
	printError("Too many terminal exons: decrease RTERMI parameter");
  
  return(nExon);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>CookingGenes.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Terminal exon construction: terminal exons are DNA regions beginning
in one acceptor site (AG) and finishing in a stop codon in frame
(TGA/TAG/TAA), not including any other previous stop codon in frame.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long BuildTerminalExons (site *Acceptor, long nAcceptors, 
                         site *Stop, long nStops,
                         long LengthSequence,
                         exonGFF* Exon,
                         long cutPoint)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Every list of signals is sorted by position due to the signal prediction
process. For every acceptor codon there are three possible exons to build
depending on the corresponding stop in frame exists. The CutPoint value
is necessary to keep the order between the set of exons predicted on one
fragment and the set predicted on the next one. The output list of exons is
sorted by Acceptor site position.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)

</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: CookingGenes                                                 *
*                                                                        *
*   Processing best gene to print by using the selected format           *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: CookingGenes.c,v 1.31 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

extern int X10;
extern int GFF;
extern int GFF3;
extern int XML;
extern int cDNA;
extern int PSEQ;
extern int tDNA;
extern int PRINTINT;

/* Local data structure to record stats about every gene */
typedef struct s_gene
{
  long nexons;
  long nintrons;
  long nutrs;
  long ncds;
  long nfeats;
  float score;
  exonGFF *start;
  exonGFF *end;
} gene;

/* Printing a protein/DNA sequence (fasta format) */
void printProt(char* Name,
               long ngen,
               char* prot,
               long nAA,
               int mode,
	       char* GenePrefix)
{
  long j;
  char header[MAXLINE];
  
  /* 1. Print the header(geneid format): protein or genomic sequence */
  if (GFF3){
    if (mode == PROT){
      sprintf(header,"\n>%s_predicted_protein_%s%s_%ld\n",
	      VERSION,
	      GenePrefix,
	      Name,
	      ngen);
    }else{
      
      if (mode == cDNA){
	sprintf(header,"\n>%s_predicted_CDS_%s%s_%ld\n",
	      VERSION,
	      GenePrefix,
	      Name,
	      ngen);
      }else{
	sprintf(header,"\n>%s_predicted_transcript_%s%s_%ld\n",
	      VERSION,
	      GenePrefix,
	      Name,
	      ngen);
      }
    }

  } else {
      if (mode == PROT){
	sprintf(header,"\n>%s%s_%ld|%s_predicted_protein_%ld|%ld_AA\n",
	      GenePrefix,
	      Name,
	      ngen,
	      VERSION,
	      ngen,
	      nAA);
      }else{
	if (mode == cDNA){
	sprintf(header,"\n>%s%s_%ld|%s_predicted_cDNA_%ld|%ld_NN\n",
	      GenePrefix,
	      Name,
	      ngen,
	      VERSION,
	      ngen,
	      nAA);
	}else{
	  sprintf(header,"\n>%s%s_%ld|%s_predicted_transcript_%ld|%ld_NN\n",
	      GenePrefix,
	      Name,
	      ngen,
	      VERSION,
	      ngen,
	      nAA);
	}
      }
  }
  /* Header left out in XML format */
  if (!XML)
    printf("%s",header);
  else
    printf("\t");
  
  /* 2. Print the input sequence */
  for(j=0; j < strlen(prot); j++)
    {
      printf("%c",prot[j]);
      if (!((j+1) % FASTALINE))
	{
	  printf("\n");
	  if (XML)
            printf("\t");
	}
    }
  printf("\n");
  
  /* One while line between 2 genes */
  if (!GFF3 && !XML && (mode == PROT))
    printf("\n");  	
}

/* Returns signal types and profiles according to the type of input exon */
void selectFeatures(char* exonType,
                    char exonStrand,
                    profile** p1,
                    profile** p2,
                    int* type1,
                    int* type2,
                    int* strand,
                    gparam* gp)
{
  if (exonStrand == '+')
    {
      *strand = FORWARD;
      if (!strcmp(exonType,sFIRST))
	{
	  *type1 = STA;
	  *type2 = DON;
	  *p1 = gp->StartProfile;
	  *p2 = gp->DonorProfile;
	}
      if (!strcmp(exonType,sINTERNAL))
	{
	  *type1 = ACC;
	  *type2 = DON;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->DonorProfile;    
	}
      if (!strcmp(exonType,sZEROLENGTH))
	{
	  *type1 = ACC;
	  *type2 = DON;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->DonorProfile;    
	}
      if (!strcmp(exonType,sTERMINAL))
	{
	  *type1 = ACC;
	  *type2 = STO;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->StopProfile;    
	}
      if (!strcmp(exonType,sSINGLE))
	{
	  *type1 = STA;
	  *type2 = STO;
	  *p1 = gp->StartProfile;
	  *p2 = gp->StopProfile;    
	}
      if (!strcmp(exonType,sINTRON))
	{
	  *type1 = ACC;
	  *type2 = DON;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTRINTRON))
	{
	  *type1 = ACC;
	  *type2 = DON;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTR5INTRON))
	{
	  *type1 = ACC;
	  *type2 = DON;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTR3INTRON))
	{
	  *type1 = ACC;
	  *type2 = DON;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTRFIRST))
	{
	  *type1 = TSS;
	  *type2 = DON;
	  *p1 = gp->StartProfile;
	  *p2 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTRFIRSTHALF))
	{
	  *type1 = TSS;
	  *type2 = STA;
	  *p1 = gp->StartProfile;
	  *p2 = gp->StartProfile;		      
	}
      if (!strcmp(exonType,sUTRINTERNAL))
	{
	  *type1 = ACC;
	  *type2 = DON;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTR5INTERNALHALF))
	{
	  *type1 = ACC;
	  *type2 = STA;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->StartProfile;		      
	}
      if (!strcmp(exonType,sUTR3INTERNALHALF))
	{
	  *type1 = STO;
	  *type2 = DON;
	  *p1 = gp->StopProfile;
	  *p2 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTRTERMINAL))
	{
	  *type1 = ACC;
	  *type2 = TES;
	  *p1 = gp->AcceptorProfile;
	  *p2 = gp->StopProfile;		      
	}
      if (!strcmp(exonType,sUTRTERMINALHALF))
	{
	  *type1 = STO;
	  *type2 = TES;
	  *p1 = gp->StopProfile;
	  *p2 = gp->StopProfile;		      
	}
    }
  /* Reverse strand */
  else
    {
      *strand = REVERSE;
      if (!strcmp(exonType,sFIRST))
	{
	  *type2 = STA;
	  *type1 = DON;
	  *p2 = gp->StartProfile;
	  *p1 = gp->DonorProfile;    
	}
      if (!strcmp(exonType,sINTERNAL))
	{
	  *type2 = ACC;
	  *type1 = DON;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->DonorProfile;    
	}
      if (!strcmp(exonType,sZEROLENGTH))
	{
	  *type2 = ACC;
	  *type1 = DON;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->DonorProfile;    
	}
      if (!strcmp(exonType,sINTRON))
	{
	  *type2 = ACC;
	  *type1 = DON;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->DonorProfile;
	}
      if (!strcmp(exonType,sUTRINTRON))
	{
	  *type2 = ACC;
	  *type1 = DON;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->DonorProfile;
	}
      if (!strcmp(exonType,sUTR5INTRON))
	{
	  *type2 = ACC;
	  *type1 = DON;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->DonorProfile;
	}
      if (!strcmp(exonType,sUTR3INTRON))
	{
	  *type2 = ACC;
	  *type1 = DON;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->DonorProfile;
	}
      if (!strcmp(exonType,sTERMINAL))
	{
	  *type2 = ACC;
	  *type1 = STO;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->StopProfile;    
	}
      if (!strcmp(exonType,sSINGLE))
	{
	  *type2 = STA;
	  *type1 = STO;
	  *p2 = gp->StartProfile;
	  *p1 = gp->StopProfile;    
	}
       if (!strcmp(exonType,sUTRFIRST))
	{
	  *type2 = TSS;
	  *type1 = DON;
	  *p2 = gp->StartProfile;
	  *p1 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTRFIRSTHALF))
	{
	  *type2 = TSS;
	  *type1 = STA;
	  *p2 = gp->StartProfile;
	  *p1 = gp->StartProfile;		      
	}
      if (!strcmp(exonType,sUTRINTERNAL))
	{
	  *type2 = ACC;
	  *type1 = DON;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTR5INTERNALHALF))
	{
	  *type2 = ACC;
	  *type1 = STA;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->StartProfile;		      
	}
      if (!strcmp(exonType,sUTR3INTERNALHALF))
	{
	  *type2 = STO;
	  *type1 = DON;
	  *p2 = gp->StopProfile;
	  *p1 = gp->DonorProfile;		      
	}
      if (!strcmp(exonType,sUTRTERMINAL))
	{
	  *type2 = ACC;
	  *type1 = TES;
	  *p2 = gp->AcceptorProfile;
	  *p1 = gp->StopProfile;		      
	}
      if (!strcmp(exonType,sUTRTERMINALHALF))
	{
	  *type2 = STO;
	  *type1 = TES;
	  *p2 = gp->StopProfile;
	  *p1 = gp->StopProfile;		      
	}
    }
}

/* Processing of genes to make pretty printing afterwards */
/* artScore is the value that must be substracted from total score (forced evidences) */
long CookingInfo(exonGFF* eorig,
                 gene info[],
                 double* artScore)
{
  /* Identifier of current gene */
  long igen;
  int stop,stop1,stop2,currentIsUTR;
  exonGFF* e;
/*   char mess[MAXSTRING]; */
  /* Reset counters into the gene information structure */
  currentIsUTR=0;
  *artScore = 0.0;
  e = eorig;
  for(igen=0; igen < MAXGENE; igen++)
    {
      info[igen].nexons = 0;
      info[igen].nutrs = 0;
      info[igen].ncds = 0;
      info[igen].nintrons = 0;
      info[igen].nfeats = 0;
      info[igen].score = 0.0;
    }
  
  /* Pointer jumping back travelling across exons of multiple genes */
  /* starting from the last exon of the last gene (bottom-up) */
  igen = 0;
  stop = (e->Strand == '*');
  while (!stop)
    {
      /* A. Skip BEGIN/END features */
      if (!strcmp(e->Type,sEND) || !strcmp(e->Type,sBEGIN))
	{
	  /* Skip this feature: substract the score from the total score */
	  *artScore = *artScore + MAXSCORE;

	  /* JUMP! */
	  e = (e-> PreviousExon);
	  stop = (e->Strand == '*');
	}
      else
	{	    
	  /* C. Reverse Genes: (BOTTOM) First->Internal->...->Terminal (TOP) */
	  if (e->Strand == '-')
	    {	
	      info[igen].start = e;
	      info[igen].end = e;
	      info[igen].nfeats++;
	      if (strcmp(e->Type,sINTRON)
		  && strcmp(e->Type,sUTRINTRON)
		  && strcmp(e->Type,sUTR5INTRON)
		  && strcmp(e->Type,sUTR3INTRON)
		  && strcmp(e->Type,sUTRFIRSTHALF)
		  && strcmp(e->Type,sUTR5INTERNALHALF)
		  && strcmp(e->Type,sUTR3INTERNALHALF)
		  && strcmp(e->Type,sUTRTERMINALHALF)){
		info[igen].nexons++;
	      }
	      if (strcmp(e->Type,sINTRON)
		  && strcmp(e->Type,sUTRINTRON)
		  && strcmp(e->Type,sUTR5INTRON)
		  && strcmp(e->Type,sUTR3INTRON)
		  && strcmp(e->Type,sFIRST)
		  && strcmp(e->Type,sINTERNAL)
		  && strcmp(e->Type,sTERMINAL)
		  && strcmp(e->Type,sSINGLE)){
		info[igen].nutrs++;
	      }

	      if (!strcmp(e->Type,sFIRST)
		  || !strcmp(e->Type,sINTERNAL)
		  || !strcmp(e->Type,sTERMINAL)
		  || !strcmp(e->Type,sSINGLE)
		  ){
		info[igen].ncds++;
	      }
	      /* Evidences (annotations) not added if infinitum score */
	      if (e->Score==MAXSCORE)
		*artScore = *artScore + MAXSCORE;
	      else
		info[igen].score += e->Score;
	
	      /* if(!strcmp(e->Type,sUTRFIRSTHALF)||!strcmp(e->Type,sUTR5INTERNALHALF)){ */
		if(!strcmp(e->Type,sUTRFIRSTHALF)||!strcmp(e->Type,sUTR5INTERNALHALF)||!strcmp(e->Type,sUTRFIRST)){
		currentIsUTR = 1;
				    
	      }else{
		currentIsUTR = 0;
	      } 			  
	      /* JUMP! */
	      e = (e-> PreviousExon);       
	      /* stop means end of processing */
	      stop = (e->Strand == '*');
	      /* stop1 means change of gene: new gene found */
	      stop1 = ((!strcmp(e->Type,sFIRST)&&!currentIsUTR) ||
		       (!strcmp(e->Type,sSINGLE)&&!currentIsUTR) || 
		       (!strcmp(e->Type,sUTR5INTERNALHALF)&&!currentIsUTR) || 
		       !strcmp(e->Type,sPROMOTER) || 
		       !strcmp(e->Type,sBEGIN) ||
		       !strcmp(e->Type,sUTRFIRST) ||
		       !strcmp(e->Type,sUTRFIRSTHALF) ||
		       !strcmp(e->Type,sBEGIN) ||
		       e->Strand == '+');
	      while( !stop && !stop1 )
				    
		{  
		  info[igen].nfeats++;
		  if (strcmp(e->Type,sINTRON)
		      && strcmp(e->Type,sUTRINTRON)
		      && strcmp(e->Type,sUTR5INTRON)
		      && strcmp(e->Type,sUTR3INTRON)
		      && strcmp(e->Type,sUTRFIRSTHALF)
		      && strcmp(e->Type,sUTR5INTERNALHALF)
		      && strcmp(e->Type,sUTR3INTERNALHALF)
		      && strcmp(e->Type,sUTRTERMINALHALF)){
		    info[igen].nexons++;
		  }
		  if (strcmp(e->Type,sINTRON)
		      && strcmp(e->Type,sUTRINTRON)
		      && strcmp(e->Type,sUTR5INTRON)
		      && strcmp(e->Type,sUTR3INTRON)
		      && strcmp(e->Type,sFIRST)
		      && strcmp(e->Type,sINTERNAL)
		      && strcmp(e->Type,sTERMINAL)
		      && strcmp(e->Type,sSINGLE)){
		    info[igen].nutrs++;
		  }
		  if (!strcmp(e->Type,sFIRST)
		      || !strcmp(e->Type,sINTERNAL)
		      || !strcmp(e->Type,sTERMINAL)
		      || !strcmp(e->Type,sSINGLE)
		      ){
		    info[igen].ncds++;
		  }
		  /* Evidences (annotations) not summed if infinite score */
		  if (e->Score==MAXSCORE)
		    *artScore = *artScore + MAXSCORE;
		  else
		    info[igen].score += e->Score;
		  info[igen].end = e;
		  if(!strcmp(e->Type,sUTRFIRSTHALF)||!strcmp(e->Type,sUTR5INTERNALHALF)||!strcmp(e->Type,sUTRFIRST)){
		/*if(!strcmp(e->Type,sUTRFIRSTHALF)||!strcmp(e->Type,sUTR5INTERNALHALF)){*/
		    currentIsUTR = 1;
				    
		  }else{
		    currentIsUTR = 0;
		  }			  
		  /* JUMP loop! */
		  e = (e-> PreviousExon);
		  stop = (e->Strand == '*');
		  stop1 = ((!strcmp(e->Type,sFIRST)&&!currentIsUTR) ||  
			   (!strcmp(e->Type,sSINGLE)&&!currentIsUTR) ||
			   !strcmp(e->Type,sPROMOTER) || 
			   !strcmp(e->Type,sBEGIN) ||
			   !strcmp(e->Type,sUTRFIRST) ||
			   !strcmp(e->Type,sUTRFIRSTHALF) || 
			   e->Strand == '+'); 
					  
		  
		} 
	    }
	  else
	    {
	      /* D. Forward Genes: (BOTTOM) Terminal->Internal->...->First (TOP) */
	      if (e->Strand == '+')
		{
		  info[igen].start = e;
		  info[igen].end = e;
		  info[igen].nfeats++;
		  if (strcmp(e->Type,sINTRON)
		      && strcmp(e->Type,sUTRINTRON)
		      && strcmp(e->Type,sUTR5INTRON)
		      && strcmp(e->Type,sUTR3INTRON)
		      && strcmp(e->Type,sUTRFIRSTHALF)
		      && strcmp(e->Type,sUTR5INTERNALHALF)
		      && strcmp(e->Type,sUTR3INTERNALHALF)
		      && strcmp(e->Type,sUTRTERMINALHALF)){
		    info[igen].nexons++;
		  }
		  if (strcmp(e->Type,sINTRON)
		      && strcmp(e->Type,sUTRINTRON)
		      && strcmp(e->Type,sUTR5INTRON)
		      && strcmp(e->Type,sUTR3INTRON)
		      && strcmp(e->Type,sFIRST)
		      && strcmp(e->Type,sINTERNAL)
		      && strcmp(e->Type,sTERMINAL)
		      && strcmp(e->Type,sSINGLE)){
		    info[igen].nutrs++;
		  }
		  if (!strcmp(e->Type,sFIRST)
		      || !strcmp(e->Type,sINTERNAL)
		      || !strcmp(e->Type,sTERMINAL)
		      || !strcmp(e->Type,sSINGLE)
		      ){
		    info[igen].ncds++;
		  }
		  if (e->Score==MAXSCORE)
		    *artScore = *artScore + MAXSCORE;
		  else
		    info[igen].score += e->Score;
			
		  if(!strcmp(e->Type,sUTRTERMINALHALF)||!strcmp(e->Type,sUTR3INTERNALHALF)){
		    currentIsUTR = 1;
				    
		  }else{
		    currentIsUTR = 0;
		  }
		  /* JUMP */
		  e = (e-> PreviousExon);  
		  stop = (e->Strand == '*');
		  /* stop2 means change of gene */
		  stop2 = ((!strcmp(e->Type,sTERMINAL)&&!currentIsUTR) ||  
			   (!strcmp(e->Type,sSINGLE)&&!currentIsUTR) ||
			   !strcmp(e->Type,sPROMOTER) ||
			   !strcmp(e->Type,sBEGIN) ||
			   !strcmp(e->Type,sUTRTERMINAL) ||
			   !strcmp(e->Type,sUTRTERMINALHALF) ||
			   e->Strand == '-'); 
		
		
		  while( !stop && !stop2 )
		    { 
		      info[igen].nfeats++;
		      if (strcmp(e->Type,sINTRON)
			  && strcmp(e->Type,sUTRINTRON)
			  && strcmp(e->Type,sUTR5INTRON)
			  && strcmp(e->Type,sUTR3INTRON)
			  && strcmp(e->Type,sUTRFIRSTHALF)
			  && strcmp(e->Type,sUTR5INTERNALHALF)
			  && strcmp(e->Type,sUTR3INTERNALHALF)
			  && strcmp(e->Type,sUTRTERMINALHALF)){
			info[igen].nexons++;
		      }
		      if (strcmp(e->Type,sINTRON)
			  && strcmp(e->Type,sUTRINTRON)
			  && strcmp(e->Type,sUTR5INTRON)
			  && strcmp(e->Type,sUTR3INTRON)
			  && strcmp(e->Type,sFIRST)
			  && strcmp(e->Type,sINTERNAL)
			  && strcmp(e->Type,sTERMINAL)
			  && strcmp(e->Type,sSINGLE)){
			info[igen].nutrs++;
		      }
		      if (!strcmp(e->Type,sFIRST)
			  || !strcmp(e->Type,sINTERNAL)
			  || !strcmp(e->Type,sTERMINAL)
			  || !strcmp(e->Type,sSINGLE)
			  ){
			info[igen].ncds++;
		      }
		      /* Evidences (annotations) not added if infinitum score */
		      if (e->Score==MAXSCORE)
			*artScore = *artScore + MAXSCORE;
		      else
			info[igen].score += e->Score;
		      info[igen].end = e;
		      if(!strcmp(e->Type,sUTRTERMINALHALF)||!strcmp(e->Type,sUTR3INTERNALHALF)){
			currentIsUTR = 1;
				    
		      }else{
			currentIsUTR = 0;
		      }				
		      /* JUMP loop! */
		      e = (e-> PreviousExon);
		      stop = (e->Strand == '*');
		      stop2 = ((!strcmp(e->Type,sTERMINAL)&&!currentIsUTR) ||
			       (!strcmp(e->Type,sSINGLE)&&!currentIsUTR) ||
			       !strcmp(e->Type,sPROMOTER) || 
			       !strcmp(e->Type,sBEGIN) ||
			       !strcmp(e->Type,sUTRTERMINAL) ||
			       !strcmp(e->Type,sUTRTERMINALHALF) ||
			       e->Strand == '-'); 
		    }	
		}
	    }
	  info[igen].nintrons =  info[igen].nexons - 1;
	  igen++;
	} 
    }
  
  return (igen);
}

/* Print a gene according to formatted output selected and info structure */
/* taa[exon][0] means first amino acid id. and taa[exon][1] means last one */
void PrintGene(exonGFF* start,
               exonGFF* end,
               exonGFF* last,
               char Name[],
               char* s,
               gparam* gp,
               dict* dAA,
               long igen,
               long nAA,
               int** tAA,
               long cexons,
	       long cintrons,
	       long ccds,
	       long cutrs,
	       long cfeats,
	       gene* info, long geneindex,
	       char* GenePrefix)
{
  exonGFF* eaux;
  profile* p1;
  profile* p2;
  int type1;
  int type2;
  int strand;
  int intronnum = 0;
  int exonnum = 1;
  int cdsnum = 1;
  int utrnum = 1;
  int featnum =0;
/*   char mess[MAXSTRING]; */
/*  if (start != end){ */
   eaux = start->PreviousExon;
/*    if (((!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE))&&(!strcmp(last->Type,sUTR3INTERNALHALF)||!strcmp(last->Type,sUTRTERMINALHALF)))){ */
/*      sprintf(mess,"cexons: %ld",cexons);printMess(mess);  */
/*    } */
   if (strcmp(start->Type,sINTRON)
      && strcmp(start->Type,sUTRINTRON)
      && strcmp(start->Type,sUTR5INTRON)
      && strcmp(start->Type,sUTR3INTRON)

      &&!((!strcmp(start->Type,sUTRFIRSTHALF)||!strcmp(start->Type,sUTR5INTERNALHALF))&&(!strcmp(last->Type,sFIRST)||!strcmp(last->Type,sSINGLE)))
      &&!((!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE))&&(!strcmp(last->Type,sUTR3INTERNALHALF)||!strcmp(last->Type,sUTRTERMINALHALF)))
       &&!((!strcmp(last->Type,sUTRFIRSTHALF)||!strcmp(last->Type,sUTR5INTERNALHALF))&&(!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sSINGLE)))
       &&!((!strcmp(last->Type,sTERMINAL)||!strcmp(last->Type,sSINGLE))&&(!strcmp(start->Type,sUTR3INTERNALHALF)||!strcmp(start->Type,sUTRTERMINALHALF)))
      
       ){
    cexons++;
		      
  }	      
/*  }else{ */

/*  } */
  
  if (strcmp(start->Type,sINTRON)
      && strcmp(start->Type,sUTRINTRON)
      && strcmp(start->Type,sUTR5INTRON)
      && strcmp(start->Type,sUTR3INTRON)
      && strcmp(start->Type,sFIRST)
      && strcmp(start->Type,sINTERNAL)
      && strcmp(start->Type,sTERMINAL)
      && strcmp(start->Type,sSINGLE)){
    cutrs++;
  }else{
    if (strcmp(start->Type,sINTRON)
	&& strcmp(start->Type,sUTRINTRON)
	&& strcmp(start->Type,sUTR5INTRON)
	&& strcmp(start->Type,sUTR3INTRON)){
      ccds++;
    }
  }
  cfeats++;
/* a. Recursive case */
  if (start != end)
    {
      eaux = start->PreviousExon;
      /*	if (PRINTINT && strcmp(start->Type,sINTRON) && strcmp(start->Type,sUTRINTRON) && strcmp(start->Type,sUTR5INTRON)&& strcmp(start->Type,sUTR3INTRON)&&*/
	if (strcmp(start->Type,sINTRON) && strcmp(start->Type,sUTRINTRON) && strcmp(start->Type,sUTR5INTRON)&& strcmp(start->Type,sUTR3INTRON)&&
	  !(
	    ((start->Strand == '-')&& (!strcmp(start->Type,sUTRFIRSTHALF)||!strcmp(start->Type,sUTR5INTERNALHALF))&&(!strcmp(eaux->Type,sFIRST)||!strcmp(eaux->Type,sSINGLE)))||
	    ((start->Strand == '+')&& (!strcmp(eaux->Type,sUTRFIRSTHALF)||!strcmp(eaux->Type,sUTR5INTERNALHALF))&&(!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sSINGLE)))||
	    ((start->Strand == '-')&& (!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE))&&(!strcmp(eaux->Type,sUTR3INTERNALHALF)||!strcmp(eaux->Type,sUTRTERMINALHALF)))||
	    ((start->Strand == '+')&& (!strcmp(eaux->Type,sTERMINAL)||!strcmp(eaux->Type,sSINGLE))&&(!strcmp(start->Type,sUTR3INTERNALHALF)||!strcmp(start->Type,sUTRTERMINALHALF)))
	    )
	  ){
	cintrons++;
      }
      /* a.1. Recursive call to print before the rest of the gene */
	/*cexons = cintrons; +(cfeats - (ccds +cutrs)) + 1;*/
      PrintGene(eaux,end,start,Name,s,gp,dAA,igen,nAA,tAA,cexons,cintrons,ccds,cutrs,cfeats,info,geneindex,GenePrefix);
/*       cexons = cintrons+(cfeats - ccds -cutrs) + 1; */
      if (strcmp(start->Type,sINTRON)&&strcmp(start->Type,sUTRINTRON)&&strcmp(start->Type,sUTR5INTRON)&&strcmp(start->Type,sUTR3INTRON)){
	/* a.2. printing this exon: XML, extend, gff or geneid format */      
	if (XML)
	  {
	    selectFeatures(start->Type,start->Strand,
			   &p1,&p2,&type1,&type2,&strand,gp);
	    if (!strcmp(end->Type,sFIRST)||!strcmp(start->Type,sINTERNAL)||!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE)){
		cdsnum = (start->Strand == '-')? ccds: info[geneindex].ncds - ccds + 1;
		PrintXMLExon(start,Name,igen,cdsnum,type1,type2,GenePrefix);
	    }else{
		utrnum = (start->Strand == '-')? cutrs: info[geneindex].nutrs - cutrs + 1;
		PrintXMLExon(start,Name,igen,utrnum,type1,type2,GenePrefix);
	    }
	  }
	else 
	  if (X10)
	    {
	      /* Print both sites of exon Start */
	      selectFeatures(start->Type,start->Strand,
			     &p1,&p2,&type1,&type2,&strand,gp);
	      PrintSite(start->Acceptor,type1,Name,strand,s,p1);
	      if (!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sINTERNAL)||!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE)){
		cdsnum = (start->Strand == '-')? ccds: info[geneindex].ncds - ccds + 1;
		PrintGCDS(start,Name,s,dAA,igen,tAA[cfeats - COFFSET][0],tAA[cfeats - COFFSET][1],nAA,cdsnum,GenePrefix);
	      }else{
		utrnum = (start->Strand == '-')? cutrs: info[geneindex].nutrs - cutrs + 1;
		PrintGUTR(start,Name,s,igen,utrnum,GenePrefix);
	      }
	      PrintSite(start->Donor,type2,Name,strand,s,p2);
	    }
	  else {	    
	    /*if (PRINTINT && (strcmp(eaux->Type,sINTRON)&&strcmp(eaux->Type,sUTRINTRON)&&strcmp(eaux->Type,sUTR5INTRON)&&strcmp(eaux->Type,sUTR3INTRON))&&*/

	    if ((strcmp(eaux->Type,sINTRON)&&strcmp(eaux->Type,sUTRINTRON)&&strcmp(eaux->Type,sUTR5INTRON)&&strcmp(eaux->Type,sUTR3INTRON))&&
		!(
		 ((start->Strand == '-')&& (!strcmp(start->Type,sUTRFIRSTHALF)||!strcmp(start->Type,sUTR5INTERNALHALF))&&(!strcmp(eaux->Type,sFIRST)||!strcmp(eaux->Type,sSINGLE)))||
		 ((start->Strand == '+')&& (!strcmp(eaux->Type,sUTRFIRSTHALF)||!strcmp(eaux->Type,sUTR5INTERNALHALF))&&(!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sSINGLE)))||
		 ((start->Strand == '-')&& (!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE))&&(!strcmp(eaux->Type,sUTR3INTERNALHALF)||!strcmp(eaux->Type,sUTRTERMINALHALF)))||
		 ((start->Strand == '+')&& (!strcmp(eaux->Type,sTERMINAL)||!strcmp(eaux->Type,sSINGLE))&&(!strcmp(start->Type,sUTR3INTERNALHALF)||!strcmp(start->Type,sUTRTERMINALHALF)))
		 )
		){
	      intronnum = (start->Strand == '-')? cintrons: info[geneindex].nintrons - cintrons + 1;
	      if (PRINTINT){PrintGIntron(eaux,start,Name,igen,intronnum,GenePrefix,0,0.0,start->Type);}
	    }
	    /*this is for CDS and UTR features*/
	    if (!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sINTERNAL)||!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE)){
	      cdsnum = (start->Strand == '-')? ccds: info[geneindex].ncds - ccds + 1;
	      PrintGCDS(start,Name,s,dAA,igen,tAA[cfeats - COFFSET][0],tAA[cfeats- COFFSET][1],nAA,cdsnum,GenePrefix);
	    }else{
	      utrnum = (start->Strand == '-')? cutrs: info[geneindex].nutrs - cutrs + 1;
	      PrintGUTR(start,Name,s,igen,utrnum,GenePrefix);
	    }
	    if(
		 ((start->Strand == '-')&& (!strcmp(start->Type,sUTRFIRSTHALF)||!strcmp(start->Type,sUTR5INTERNALHALF))&&(!strcmp(eaux->Type,sFIRST)||!strcmp(eaux->Type,sSINGLE)))||
		 ((start->Strand == '+')&& (!strcmp(eaux->Type,sUTRFIRSTHALF)||!strcmp(eaux->Type,sUTR5INTERNALHALF))&&(!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sSINGLE)))||
		 ((start->Strand == '-')&& (!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE))&&(!strcmp(eaux->Type,sUTR3INTERNALHALF)||!strcmp(eaux->Type,sUTRTERMINALHALF)))||
		 ((start->Strand == '+')&& (!strcmp(eaux->Type,sTERMINAL)||!strcmp(eaux->Type,sSINGLE))&&(!strcmp(start->Type,sUTR3INTERNALHALF)||!strcmp(start->Type,sUTRTERMINALHALF)))
	       ){
	      if (!(((start->Strand == '+')&&(!strcmp(start->Type,sSINGLE))&&(!strcmp(last->Type,sUTR3INTERNALHALF)||!strcmp(last->Type,sUTRTERMINALHALF)))
		    ||
		    ((start->Strand == '-')&&(!strcmp(start->Type,sSINGLE))&&(!strcmp(last->Type,sUTR5INTERNALHALF)||!strcmp(last->Type,sUTRFIRSTHALF))))
		  ){
		if(((start->Strand == '+')&&(!strcmp(eaux->Type,sSINGLE))&&(eaux!=end)&&(!strcmp(eaux->PreviousExon->Type,sUTRFIRSTHALF)||!strcmp(eaux->PreviousExon->Type,sUTR5INTERNALHALF)))
		   ||
		   ((start->Strand == '-')&&(!strcmp(eaux->Type,sSINGLE))&&(eaux!=end)&&(!strcmp(eaux->PreviousExon->Type,sUTRTERMINALHALF)||!strcmp(eaux->PreviousExon->Type,sUTR3INTERNALHALF)))
		   ){
		  
/* 		  sprintf(mess,"cexons: %ld",cexons);printMess(mess); */
		  exonnum = (start->Strand == '-')? (cexons?cexons:1): info[geneindex].nexons - cexons + 1;
/* 		  exonnum = intronnum + 1; */
		  PrintGExon(start,3,Name,igen,exonnum,GenePrefix,0,0.0);
		}else{
		  
/* 		  sprintf(mess,"cexons: %ld",cexons);printMess(mess); */
		  exonnum = (start->Strand == '-')? (cexons?cexons:1): info[geneindex].nexons - cexons + 1;
/* 		  exonnum = intronnum + 1; */
		  PrintGExon(start,2,Name,igen,exonnum,GenePrefix,0,0.0);
		}
	      }
	      
	    }else{
	      if(
		 !(((last->Strand == '-')&& (!strcmp(last->Type,sUTRFIRSTHALF)||!strcmp(last->Type,sUTR5INTERNALHALF))&&(!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sSINGLE)))||
		 ((last->Strand == '+')&& (!strcmp(start->Type,sUTRFIRSTHALF)||!strcmp(start->Type,sUTR5INTERNALHALF))&&(!strcmp(last->Type,sFIRST)||!strcmp(last->Type,sSINGLE)))||
		 ((last->Strand == '-')&& (!strcmp(last->Type,sTERMINAL)||!strcmp(last->Type,sSINGLE))&&(!strcmp(start->Type,sUTR3INTERNALHALF)||!strcmp(start->Type,sUTRTERMINALHALF)))||
		 ((last->Strand == '+')&& (!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE))&&(!strcmp(last->Type,sUTR3INTERNALHALF)||!strcmp(last->Type,sUTRTERMINALHALF)))
		 )){
 		exonnum = (start->Strand == '-')? (cexons?cexons:1): info[geneindex].nexons - cexons + 1; 
		/* exonnum = intronnum + 1; */  
		PrintGExon(start,1,Name,igen,exonnum,GenePrefix,0,0.0);
	      }
	    }
	  }
      }else{
	intronnum = (start->Strand == '-')? cintrons: info[geneindex].nintrons - cintrons + 1;  
	if (PRINTINT){
	  PrintGIntron(eaux,last,Name,igen,intronnum,GenePrefix,1,start->Score,start->Type);	  
	}
      }
    }
  else
    {
      if (strcmp(start->Type,sINTRON)&&strcmp(start->Type,sUTRINTRON)&&strcmp(start->Type,sUTR5INTRON)&&strcmp(start->Type,sUTR3INTRON)){
	/* b. Trivial case: not recursive */
	/* b.1. printing this exon: XML, extend, gff or geneid format */      
	if (XML)
	  {
	    selectFeatures(end->Type,end->Strand,
			   &p1,&p2,&type1,&type2,&strand,gp);
	    if (!strcmp(end->Type,sFIRST)||!strcmp(start->Type,sINTERNAL)||!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE)){
		cdsnum = (start->Strand == '-')? ccds: info[geneindex].ncds - ccds + 1;
		PrintXMLExon(end,Name,igen,cdsnum,type1,type2,GenePrefix);
	    }else{
		utrnum = (start->Strand == '-')? cutrs: info[geneindex].nutrs - cutrs + 1;
		PrintXMLExon(end,Name,igen,utrnum,type1,type2,GenePrefix);
	    }
	  }
	else 
	  if (X10)
	    {
	      /* Print both sites of exon End */
	      selectFeatures(end->Type,end->Strand,
			     &p1,&p2,&type1,&type2,&strand,gp);
	      PrintSite(end->Acceptor,type1,Name,strand,s,p1);
	      if (!strcmp(end->Type,sFIRST)||!strcmp(start->Type,sINTERNAL)||!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE)){
		cdsnum = (start->Strand == '-')? ccds: info[geneindex].ncds - ccds + 1;
		featnum = (start->Strand == '-')? cfeats: info[geneindex].nfeats - cfeats + 1;
		PrintGCDS(end,Name,s,dAA,igen,tAA[cfeats - COFFSET][0],tAA[cfeats - COFFSET][1],nAA,cdsnum,GenePrefix);
	      }else{
		utrnum = (start->Strand == '-')? cutrs: info[geneindex].nutrs - cutrs + 1;
		PrintGUTR(end,Name,s,igen,utrnum,GenePrefix);
	      }
	      PrintSite(end->Donor,type2,Name,strand,s,p2);
	    }
	  else {

	    if (!strcmp(end->Type,sFIRST)||!strcmp(start->Type,sINTERNAL)||!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE)){		
	      cdsnum = (start->Strand == '-')? ccds: info[geneindex].ncds - ccds + 1;
	      PrintGCDS(end,Name,s,dAA,igen,tAA[cfeats - COFFSET][0],tAA[cfeats - COFFSET][1],nAA,cdsnum,GenePrefix);
	    }else{
	      utrnum = (start->Strand == '-')? cutrs: info[geneindex].nutrs - cutrs + 1;
	      PrintGUTR(end,Name,s,igen,utrnum,GenePrefix);
	    }
	    if (strcmp(last->Type,sUTRTERMINALHALF)&&strcmp(last->Type,sUTR3INTERNALHALF)&&strcmp(last->Type,sUTRFIRSTHALF)&&strcmp(last->Type,sUTR5INTERNALHALF)
		){
	      if (!strcmp(start->Type,sFIRST)||!strcmp(start->Type,sINTERNAL)||!strcmp(start->Type,sTERMINAL)||!strcmp(start->Type,sSINGLE)){
		exonnum = (start->Strand == '-')? (cexons?cexons:1): info[geneindex].nexons - cexons + 1;
		PrintGExon(end,1,Name,igen,exonnum,GenePrefix,0,0.0);
	      }else{
		if (strcmp(start->Type,sUTRTERMINALHALF)&&strcmp(start->Type,sUTR3INTERNALHALF)&&strcmp(start->Type,sUTRFIRSTHALF)&&strcmp(start->Type,sUTR5INTERNALHALF)
		){
		  exonnum = (start->Strand == '-')? (cexons?cexons:1): info[geneindex].nexons - cexons + 1;
		  PrintGExon(end,1,Name,igen,exonnum,GenePrefix,0,0.0);
		}
	      }
	    }
	  }
      }
    }
} 

/* Main routine: post-processing of predicted genes to display them */
void CookingGenes(exonGFF* e,
                  char Name[],
                  char* s,
                  gparam* gp,
                  dict* dAA,
		  char* GenePrefix)
{
  long igen;
  long ngen;
  gene* info;
  char* prot;
  char* tmpDNA;
  char* tmpTDNA;
  long nAA, nNN, nTN;
  int** tAA;
  double artificialScore;
  long i;
  long cexons;
  long cintrons;
  long cutrs;
  long ccds;
  long cfeats;
/*   char mess[MAXSTRING]; */

  tmpDNA = NULL;
  tmpTDNA = NULL;
  

  /* Get info about each gene */
  if ((info = (gene *) calloc(MAXGENE,sizeof(gene))) == NULL)
    printError("Not enough memory: post-processing genes");
  
  /* tAA[gene][exon[0] is the first amino acid of that exon */
  /* tAA[gene][exon[1] is the last amino acid of that exon */
  /* according to the protein product for that gene */
  if ((tAA = (int**) calloc(MAXEXONGENE,sizeof(int*))) == NULL)
    printError("Not enough memory: tAA general structure");
  
  for(i=0; i<MAXEXONGENE; i++)
    if ((tAA[i] = (int*) calloc(2,sizeof(int))) == NULL)
      printError("Not enough memory: tAA[] structure");
  
  /* Post-processing of genes */
  ngen = CookingInfo(e,info,&artificialScore);
  
  /* Protein space */
  /* if (PSEQ) */
  if ((prot = (char*) calloc(MAXAA,sizeof(char))) == NULL)
    printError("Not enough memory: protein product");
  
  /* cDNA memory if required */
  if (cDNA)
    if ((tmpDNA = (char*) calloc(MAXCDNA,sizeof(char))) == NULL)
      printError("Not enough memory: cDNA product");
  /* tDNA memory if required */
  if (tDNA)
    if ((tmpTDNA = (char*) calloc(MAXCDNA,sizeof(char))) == NULL)
      printError("Not enough memory: tDNA product");
  
  /* Principal header: forced annotations not used in gene score sum */
  if (XML)
    printf(" genes=\"%ld\" score =\"%.2f\">\n", 
	   ngen,e -> GeneScore - artificialScore); 
  else
    printf("# Optimal Gene Structure. %ld genes. Score = %.2f \n", 
	   ngen,e -> GeneScore - artificialScore); 
  
  /* Pretty-printing of every gene */
  for(igen=ngen-1; igen>=0; igen--)
    {
      cexons = 0;
      cintrons = 0;
      cutrs = 0;
      ccds = 0;
      cfeats = 0;
      /* Translate gene into protein */
/*       sprintf(mess,"gene: %ld; nfeats: %ld",igen,info[igen].nfeats);printMess(mess); */
      TranslateGene(info[igen].start,s,dAA,(info[igen].nfeats),tAA,prot,&nAA);
      
      /* Get genomic DNA for exons if required */
      if (cDNA)
	GetcDNA(info[igen].start,s,(info[igen].nfeats), tmpDNA, &nNN);
      if (tDNA)
	GetTDNA(info[igen].start,s,(info[igen].nfeats), tmpTDNA, &nTN);
	  
      /* Gene header */
      if (XML)
	printf("   <gene idGene=\"%s%s.G%ld\" strand =\"%s\" exons=\"%ld\" score=\"%.2f\">\n",
	       GenePrefix,
	       Name,
	       ngen-igen,
	       (info[igen].start->Strand == '+')? xmlFORWARD : xmlREVERSE, 
	       info[igen].nexons,
	       info[igen].score);
      else     
	if (strcmp(info[igen].start->Type,sPROMOTER)){
	  printf("# Gene %ld (%s). %ld exons. %ld aa. Score = %.2f \n",
		 ngen-igen,
		 (info[igen].start->Strand == '+')? sFORWARD : sREVERSE,
		 info[igen].nexons,
		 nAA,
		 info[igen].score);
	  if (GFF3){
	    PrintGGene(info[igen].start,info[igen].end,Name,ngen-igen,info[igen].score,GenePrefix);
	    PrintGmRNA(info[igen].start,info[igen].end,Name,ngen-igen,info[igen].score,GenePrefix);
	    if (info[igen].start->Strand == '+'){
	      if (!(!strcmp(info[igen].end->Type,sSINGLE)||!strcmp(info[igen].end->Type,sFIRST)||!strcmp(info[igen].end->Type,sUTRFIRST)||!strcmp(info[igen].end->Type,sUTRFIRSTHALF))){
		/* printf("# 5 prime partial: %s\n",info[igen].end->Type); */
		info[igen].end->five_prime_partial = 1;
	      }
	      if (!(!strcmp(info[igen].start->Type,sSINGLE)||!strcmp(info[igen].start->Type,sTERMINAL)||!strcmp(info[igen].start->Type,sUTRTERMINAL)||!strcmp(info[igen].start->Type,sUTRTERMINALHALF))){
		/* printf("# 3 prime partial: %s\n",info[igen].start->Type); */
		info[igen].start->three_prime_partial = 1;
	      }
	    } else {
	      if (!(!strcmp(info[igen].start->Type,sSINGLE)||!strcmp(info[igen].start->Type,sFIRST)||!strcmp(info[igen].start->Type,sUTRFIRST)||!strcmp(info[igen].start->Type,sUTRFIRSTHALF))){
		/* printf("# 5 prime partial: %s\n",info[igen].start->Type); */
		info[igen].start->five_prime_partial = 1;
	      }
	      if (!(!strcmp(info[igen].end->Type,sSINGLE)||!strcmp(info[igen].end->Type,sTERMINAL)||!strcmp(info[igen].end->Type,sUTRTERMINAL)||!strcmp(info[igen].end->Type,sUTRTERMINALHALF))){
		/* printf("# 3 prime partial: %s\n",info[igen].end->Type); */
		info[igen].end->three_prime_partial = 1;
	      }
	    }
	  } 	 
	} else {
	  printf("# Gene %ld (%s). Promoter. %ld bp\n",
		 ngen-igen,
		 (info[igen].start->Strand == '+')? sFORWARD : sREVERSE,
		 nAA*3);
	}

      PrintGene(info[igen].start, info[igen].end, info[igen].end, Name, s, gp, dAA, ngen-igen,
		nAA,tAA,cexons,cintrons,ccds,cutrs,cfeats,info,igen,GenePrefix);

      if (GFF3)
    	printf ("###\n");
      /* [cDNA] and translated protein */
      if (XML)
	{
	  if (tDNA)
	    {
	      printf("      <tDNA length=\"%ld\">\n",nTN);
	      /* cDNA in FASTA format */
	      printProt(Name,ngen-igen,tmpTDNA,nTN,TDNA,GenePrefix);
	      printf("      </tDNA>\n");
	    }
	  if (cDNA)
	    {
	      printf("      <cDNA length=\"%ld\">\n",nNN);
	      /* cDNA in FASTA format */
	      printProt(Name,ngen-igen,tmpDNA,nNN,DNA,GenePrefix);
	      printf("      </cDNA>\n");
	    }
	  if (PSEQ && nAA > 0) {
	    if (strcmp(info[igen].start->Type,sPROMOTER))
	      {
		printf("      <protein length=\"%ld\">\n",nAA);
		/* Protein in FASTA format */
		printProt(Name,ngen-igen,prot,nAA,PROT,GenePrefix);
		printf("      </protein>\n");
	      }
	  }
	  printf("   </gene>\n");
	}
      else
	if (!(GFF))
	  {
	    /* cDNA */
	    if (tDNA)
	      printProt(Name,ngen-igen,tmpTDNA,nTN,TDNA,GenePrefix);
	    if (cDNA && nNN > 0)
	      printProt(Name,ngen-igen,tmpDNA,nNN,DNA,GenePrefix);
			
	    /* Protein in FASTA format (except promoters) */
	    if (PSEQ && nAA > 0) {
	      if (strcmp(info[igen].start->Type,sPROMOTER))
		printProt(Name,ngen-igen,prot,nAA,PROT,GenePrefix);
	    }
	    else
	      if (!cDNA && !tDNA)
		printf("\n");
	  }
    }

  if (GFF3){
    if (PSEQ || cDNA || tDNA)
      printf("\n##FASTA\n");
    /* Pretty-printing of every gene */
    if (PSEQ) {
      for(igen=ngen-1; igen>=0; igen--)
	{
	  
	  
	  /* Translate gene into protein */
	  TranslateGene(info[igen].start,s,dAA,(info[igen].nfeats),tAA,prot,&nAA);
	  /* Protein in FASTA format (except promoters) */
	  if (strcmp(info[igen].start->Type,sPROMOTER) && nAA>0)
	    printProt(Name,ngen-igen,prot,nAA,PROT,GenePrefix);

	}
    }
    if (cDNA){
      /* Pretty-printing of every gene */
      for(igen=ngen-1; igen>=0; igen--)
	{
	  GetcDNA(info[igen].start,s,(info[igen].nfeats), tmpDNA, &nNN);
	  if (nNN > 0)
	    printProt(Name,ngen-igen,tmpDNA,nNN,DNA,GenePrefix);

	}
    }
    if (tDNA){
      /* Pretty-printing of every gene */
      for(igen=ngen-1; igen>=0; igen--)
	{
	  GetTDNA(info[igen].start,s,(info[igen].nfeats), tmpTDNA, &nTN);
	  printProt(Name,ngen-igen,tmpTDNA,nTN,TDNA,GenePrefix);

	}
    }
  }
	
  /* Freedom operations */
  if (PSEQ)
    free(prot);
  free(info);
  for(i=0; i<MAXEXONGENE; i++)
    free(tAA[i]);
  if (cDNA)
    free(tmpDNA);
}


/*************************************************************************/

/* DEBUG: quick-printing of exons */
void PrintExonGFF (exonGFF *e, char Name[], char Source[])
{
  printf("%s\t%s\t%s\t%ld\t%ld\t%f\t%c\t%hd\t(%s)\n",
         Name,
         Source,
         e->Type,
         e->Acceptor->Position + e->offset1,
         e->Donor->Position + e->offset2,
         e->Score,
         e->Strand,
         e->Frame,
         e->Group);
}

/* DEBUG: quick-printing of genes */
void PrintGeneGFF(exonGFF *e, char Name[], char Source[])
{
  if ((e-> PreviousExon)->Strand != '*') 
    PrintGeneGFF(e->PreviousExon,Name,Source);
  PrintExonGFF (e,Name, Source);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>ComputeStopInfo.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Genes are series of connected exons. It sometimes happens that one stop codon is made up by
the final nucleotides of the left exon and the last nucleotides of the right one. To avoid
this situation, geneid records these features for every exon. Then, during the assembly, this
requirement is evaluated.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void ComputeStopInfo(exonGFF* e, char* s)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Record which nucleotides were at the end of the current exon according to the content
of the input sequence. Depending on the <tt>lValue</tt> (beginning) and <tt>rValue</tt> (end), 
during the assembly, a connection will be allowed or not.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: ComputeStopInfo                                              *
*                                                                        *
*   Store information to avoid prediction of stops in coding frame       *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/* $Id: ComputeStopInfo.c,v 1.4 2011-01-13 11:06:16 talioto Exp $ */

#include "geneid.h"

/* Prevention of stop codons when assembling two consecutive exons */
void ComputeStopInfo(exonGFF* e, char* s)
{
  /* A. left Value: frame */
  if (e->Frame == 0)
	e->lValue = 0;
  else
	{
	  if (e->Frame == 1)
		{
		  if (s[e->Acceptor->Position] == 'A')
			e->lValue = 2;
		  else
			{
			  if (s[e->Acceptor->Position] == 'G')
				e->lValue = 3;
			  else
				e->lValue = 0;
			}
		}
	  else
		{
		  if (e->Frame == 2)
			{
			  if ((s[e->Acceptor->Position] == 'A' && s[e->Acceptor->Position+1] == 'G') ||
				  (s[e->Acceptor->Position] == 'A' && s[e->Acceptor->Position+1] == 'A') ||
				  (s[e->Acceptor->Position] == 'G' && s[e->Acceptor->Position+1] == 'A'))
				e->lValue = 1;
			  else
				e->lValue = 0;
			}
		}
	}

  /* B. right Value: remainder */  
  if (e->Remainder == 0)
	e->rValue = 0;
  else
	{
	  /* geneid remainder equals complement(true remainder) -> here it is rmd = 1 */
	  if (e->Remainder == 2)
		{
		  if (s[e->Donor->Position] == 'T')
			e->rValue = 1;
		  else
			e->rValue = 0;
		}
	  else
		{
		  /* geneid remainder equals complement(true remainder)-> here it is rmd = 2 */
		  if (e->Remainder == 1)
			{ 
			  if ((s[e->Donor->Position-1] == 'T') && (s[e->Donor->Position] == 'G'))
				e->rValue = 2;
			  else
				{
				  if ((s[e->Donor->Position-1] == 'T') && (s[e->Donor->Position] == 'A'))
					e->rValue = 3;
				  else
					e->rValue = 0;
				}
			}
		}
	}
}

```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>CorrectExon.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Fixing the coordinates for predicted exons. Arrays and most processing in
language C start in 0 to L-1, while positions of predictions in the real
sequence ranges from 1 to L. Moreover, stop codons are included into the
Terminal exons, Single Genes and ORFs.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void CorrectExon(exonGFF* e) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Increase/decrease positions (offset1, offset2) due to the C offset in the
arrays. Include stop codon in Terminal exons and Single genes.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void CorrectORF(exonGFF* e) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Increase/decrease positions (offset1, offset2) due to the C offset in the
arrays. Stop codon included. 
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: CorrectExon                                                  *
*                                                                        *
*   Recompute exon limits according to its type                          *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: CorrectExon.c,v 1.8 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Fixing positions in the input sequence for the input exon */
void CorrectExon(exonGFF *e)
{
  /* Correct positions of begin / end of the exon */
  /* Stop codon included into the exon */
  e->offset1 =
    ((!strcmp(e->Type,"Terminal") || !strcmp(e->Type,"Single"))
	 && e->Strand =='-') ? 
    -LENGTHCODON + COFFSET : +COFFSET;
  
  e->offset2 = 
    ((!strcmp(e->Type,"Terminal") || !strcmp(e->Type,"Single"))
	 && e->Strand =='+')? 
    LENGTHCODON + COFFSET : +COFFSET;

}
/* Fixing positions in the input sequence for the input exon */
void CorrectUTR(exonGFF *e)
{
  int startOffset = 0;
  int donorOffset = 0;
  if (!strcmp(e->Type,sUTRFIRSTHALF)||!strcmp(e->Type,sUTR5INTERNALHALF)){
    donorOffset= -1;
    e->offset1 = (e->Strand =='-') ? -donorOffset + COFFSET : +COFFSET;
    e->offset2 = (e->Strand =='+')? donorOffset + COFFSET : +COFFSET;
  }
  if (!strcmp(e->Type,sUTRTERMINALHALF)||!strcmp(e->Type,sUTR3INTERNALHALF)){
      startOffset= 1 + LENGTHCODON;
      e->offset1 = (e->Strand =='+') ? startOffset + COFFSET : +COFFSET;
      e->offset2 = (e->Strand =='-')? -startOffset + COFFSET : +COFFSET;
    }
 
  
  /* Correct positions of begin / end of the exon */


 
}
/* Fixing positions in the input sequence for the ORF */
void CorrectORF(exonGFF* e) 
{
  /* Correct positions of begin / end of the ORF */
  /* Stop codon included into the ORF */
  e->offset1 = (e->Strand =='+') ? 
    COFFSET + COFFSET : -LENGTHCODON + COFFSET;
  
  e->offset2 = (e->Strand =='+')? 
    LENGTHCODON + COFFSET : COFFSET - COFFSET;
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>Dictionary.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
This module implements a look-up table or dictionary to simulate associative
arrays by using a hash table that binds unique integer keys to gene features
such as "First" or "Internal" (combined with the strand "+" or "-"). There
is enough room for MAXENTRY different features.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void resetDict(dict* d)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Reset the counter nextFree (assign new key) and NULL pointers in the hash
table of sinonimous.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int f(char s[])
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Hash function: weighted sum of chars of the input string modulus the length
of the hash table to get an integer between 0..MAXENTRY-1.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int setkeyDict(dict* d, char s[])
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Assign a new key for the input string if it was not into the hash table.
Management of computing hash function and colissions.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int getkeyDict(dict* d, char s[])
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Finding a word into the dictionary by computing the hash function
and looking up the proper list of nodes in the hash table. NOTFOUND
is returned if the word is not found, but the key is returned if it exists.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void showDict(dict* d)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display the nodes (string,key) stored into the dictionary.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void freeNodes(pnode node)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Set free a list of sinonimous (colissions).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void freeDict(dict* d)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Set recursively free the dictionary hash table of sinonimous.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void setAADict(dict* d, char s[], char aA)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Store the Genetic Code (1 codon : 1 amino acid) in a dictionary.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>char getAADict(dict* d, char s[])
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Returns the translation of the input codon by using the Genetic Code.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)

</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: Dictionary                                                   *
*                                                                        *
*   Implementation of a look-up table by using hash tables               *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: Dictionary.c,v 1.9 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Initializing the dictionary: hash table and counter of keys */
void resetDict(dict* d)
{
  int i;
  
  for(i=0; i<MAXENTRY; i++)
    d->T[i] = NULL;
  d->nextFree = 0;
}

/* Hash Function:: String -> Integer between 0..MAXENTRY-1 */
int f(char s[])
{
  int i,total;
  
  for(i=0, total=0; i<strlen(s); i++)
    total = (i+1)*s[i] + total;
  total = total % MAXENTRY;
  
  return(total);
}

/* Assign a number-key to the new word and store it */
int setkeyDict(dict* d, char s[])
{
  int key;
  node *p;
  node *n;
  int i;
  
  /* If this word exists at the dictionary don't insert */
  key = getkeyDict(d,s);
  if (key == NOTFOUND)
    {
      i = f(s);
	  
      /* Alloc the new word */
      if ((n = (node *)malloc(sizeof(node))) == NULL)
		printError("Not enough memory: dictionary word");
	  
      /* Filling the node */
      strcpy(n->s,s);
      n->key = d->nextFree++;
      if(d->T[i] == NULL)
		{
		  n->next = NULL;
		  d->T[i] = n;
		}
      else
		{
		  /* There are more nodes in this position: Colission */
		  p = d->T[i];
		  /* Insert at the begining of the list */
		  d->T[i] = n;
		  n->next = p;
		}
      key = n->key;
    }
  return(key);
}


/* Shows the dictionary */
void showDict(dict* d)
{
  int i;
  node *p;
  
  printf("Dictionary: \n\n");
  for(i=0 ; i < MAXENTRY ; i++)
    {
      if(d->T[i]!=NULL)     
		{
		  /* There are more nodes in this position */
		  p = d->T[i];
		  /* Searching the first position free */
		  while( p!= NULL )
			{
			  printf("%-20s | \t\t\t %d\n",p->s,p->key);
			  p = p->next;
			  
			}
		}
    }    
}
/* Returns the key for the word request; NOTFOUND is Not found */ 
int getkeyDict(dict* d, char s[])
{
  int i;
  int found=0;
  int key;
  node *p;
  /* showDict(d); */
  key = NOTFOUND;

  /* Computing hash function */
  i = f(s);
  
  /* Empty list means not found */
  if(d->T[i]==NULL)
    key = NOTFOUND; 
  else
    {
      /* There are more nodes in this position: run the list */
      p = d->T[i];
      /* Searching until the first position not used */
      while( p != NULL && !found )
		{
		  /* Same hash value: compare to see if it is the same string */
		  if(!strcmp(s,p->s))
			{
			  found = 1;
			  key = p->key;
			}
		  p = p->next;
		}
      if(!found)
		key = NOTFOUND;
    }
  return(key);
}

/* Free memory of hash nodes (sinonimous) */
void freeNodes(pnode node)
{
  if (node == NULL)
    ;
  else
    {
      freeNodes(node->next);
      free(node);
    }
}

/* Free memory of the whole dictionary */
void freeDict(dict* d)
{
  int i;
  
  /* free all of the words in the dictionary */
  for(i=0; i<MAXENTRY; i++)
	{
      freeNodes(d->T[i]);
      d->T[i] = NULL;
	}
  
  /* free the dictionary */
  free(d); 
}

/* Binding the amino acid (key) to the new codon (word) */
void setAADict(dict* d, char s[], char aA)
{
  node* p;
  node* n;
  int i;
  
  i = f(s);

  /* Allocating the new word */
  if ((n = (node *)malloc(sizeof(node))) == NULL)
	printError("Not enough memory: AA dictionary node");
  
  /* Filling the node */
  strcpy(n->s,s);
  n->key = aA;
  if(d->T[i] == NULL)
	{
	  n->next = NULL;
	  d->T[i] = n;
	}
  else
	{
	  /* There are more nodes in this position: Colission */
	  p = d->T[i];
	  /* Insert at the begining of the list */
	  d->T[i] = n;
	  n->next = p;
	}
}

/* Returns the amino acid for the input codon; 'X' is Not found */ 
char getAADict(dict* d, char s[])
{
  int i;
  int found=0;
  int aa;
  node *p;

  aa = UNKNOWNAA;
  
  i = f(s);
  if(d->T[i]==NULL)
    aa = UNKNOWNAA;
  else
    {
      /* There are more nodes in this position */
      p = d->T[i];
      /* Searching until the first position free */
      while( p != NULL && !found )
		{
		  if(!strcmp(s,p->s))
			{
			  found = 1;
			  aa = p->key;
			}
		  p = p->next;
		}
      if(!found)
		aa = UNKNOWNAA;
    }
  return(aa);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>DumpHash.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Between one fragment of DNA input sequence and the next one to be
processed, some useful information must be saved to go the prediction on:
best partial genes and exons still not used in the gene assembling. But
between best partial genes, there is a lot of redundancy (the same or similar
set of exons). Every exon must be saved only once, not more, so that by
using the dumspter (hash table of backup exons), is very easy to know
whether one exon has already been copied or not. Exon features as signal
positions, exon type or strand are used to bind unique keys to these exons.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void resetDumpHash(dumpHash* h)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Initialize the hash table and set the counter of exons copied.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long fDump(exonGFF* E)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Hash function: integer computed from exon features.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void setExonDumpHash(exonGFF* E, dumpHash* h)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Insert the input exon into the dumpster hash table after have been copied.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>exonGFF* getExonDumpHash(exonGFF* E, dumpHash* h)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Finding an exon into the hash table to know it must be whether copied or not.
If it has already been copied before, the address of the copy is returned.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void freeDumpNodes(dumpNode* node)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Free recursively a list of sinonimous nodes.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void cleanDumpHash(dumpHash *h)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Free all of lists of sinonimous nodes in the hash table.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: DumpHash                                                     *
*                                                                        *
*   Hash table of exons used during backup of genes                      *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: DumpHash.c,v 1.9 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Maximum memory space to backup exons between 2 fragments of sequence */
extern long MAXBACKUPEXONS;

long MAXDUMPHASH;

/* Initialize the hash table */
void resetDumpHash(dumpHash* h)
{
  long i;
  
  MAXDUMPHASH = (long) (MAXBACKUPEXONS / HASHFACTOR);
  
  for(i=0; i<MAXDUMPHASH; i++)
    h->T[i] = NULL;
  h->total = 0;
}

/* Hash Function:: String -> Integer between 0..MAXDUMPHASH-1 */
long fDump(exonGFF* E)
{
  long sum;
  long sum2;
/*   long sum3; */
/*   long sum4; */
  long total; 
  long i;
    sum = (E->Frame * E->Acceptor->Position + E->Donor->Position); 
  
  for(i=0, sum2=0; i < strlen(E->Type); i++)
    sum2 = (i+1) * E->Type[i] + sum2;
  
  total = (sum + sum2 * E->Strand) % MAXDUMPHASH;
  
/*   sum = ((E->Frame + E->Acceptor->class) * E->Acceptor->Position + E->Donor->Position * (E->Donor->class + 1));  */
  
/*   for(i=0, sum2=0; i < strlen(E->Type); i++) */
/*     sum2 = (i+1) * E->Type[i] + sum2; */
/*   for(i=0, sum3=0; i < strlen(E->Donor->subtype); i++) */
/*     sum3 = (i+1) * E->Type[i] + sum3; */
/*   for(i=0, sum4=0; i < strlen(E->Acceptor->subtype); i++) */
/*     sum4 = (i+1) * E->Type[i] + sum4;   */
/*   total = (sum + sum2 + sum3 + sum2 * E->Strand) % MAXDUMPHASH; */
  
  return(total);
}

/* Save the new exon into the hash table */
void setExonDumpHash(exonGFF* E, dumpHash* h)
{
  dumpNode* p;
  dumpNode* n;
  long i;

  /* Computing hash value */
  i = fDump(E);
  
  /* Allocate the new node */
  if ((n = (dumpNode *)malloc(sizeof(dumpNode))) == NULL)
    printError("Not enough memory: dumpster node");
  
  /* Filling in the node with exon features */
  n->acceptor = E->Acceptor->Position;
  n->donor = E->Donor->Position;
  n->frame = E->Frame;
  n->strand = E->Strand;
  n->dclass = E->Donor->class;
  n->aclass = E->Acceptor->class;
/*   strcpy(n->dsub, E->Donor->subtype); */
/*   strcpy(n->asub, E->Acceptor->subtype); */
  strcpy(n->type,E->Type);

  n->exon = E;
  
  if(h->T[i] == NULL)
    {
      n->next = NULL;
      h->T[i] = n;
    }
  else
    {
      /* There are more nodes in this position: Colission */
      p = h->T[i];
      /* Insert at the begining of the list */
      h->T[i] = n;
      n->next = p;
    }
  
  /* How many exons have we got? */
  h->total++;
}

/* Finding an exon. Returns the address or NULL pointer */ 
exonGFF* getExonDumpHash(exonGFF* E, dumpHash* h)
{
  long i;
  int found=0;
  exonGFF* exon;
  dumpNode *p;

  exon = NULL;
  i = fDump(E);
  
  /* Nobody lives here */
  if(h->T[i]==NULL)
    exon = NULL;
  else
    {
      /* There are more nodes in this position */
      p = h->T[i];
      /* Searching until the first position free */
      while( p != NULL && !found )
		{
		  /* Searching on the synonymous list the wanted exon */
		  if ((p->acceptor == E->Acceptor->Position) &&
			  (p->donor == E->Donor->Position) &&
			  (p->frame == E->Frame) &&
			  (p->strand == E->Strand) &&
		      (p->dclass == E->Donor->class) &&
		      (p->aclass == E->Acceptor->class) &&
/* 		      (!strcmp(p->dsub,E->Acceptor->subtype))  && */
/* 		      (!strcmp(p->asub,E->Donor->subtype))  && */
		      (!strcmp(p->type,E->Type))  )
			{
			  found = 1;
			  exon = p->exon;
			}
		  p = p->next;
		}
      if (!found)
		exon = NULL;
    }
  return(exon);
}

/* Free memory of hash nodes (sinonimous) */
void freeDumpNodes(dumpNode* node)
{
  if (node == NULL)
    ;
  else
    {
      freeDumpNodes(node->next);
      free(node);
    }
}

/* Free memory of the whole hash table (dumpster is ready to work) */
void cleanDumpHash(dumpHash *h)
{
  long i;

  /* free all the exons of the hash table */
  for(i=0; i<MAXDUMPHASH; i++)
    {
      freeDumpNodes(h->T[i]);
      h->T[i] = NULL;
    }
  
  h->total = 0; 
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>FetchSequence.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Prepare the input sequence (changing lower to upper cases, if needed),
producing the reverse sense sequence which will be processed in parallel with
the original sequence.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int complement(int c)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Return the complementary nucleotide to c.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long FetchSequence(char *s, char* r)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Running from both ends in the input sequence, reversing and complementing
the nucleotides to produce the reverse sense sequence. Return the length of
both sequences. Output sequence has been previously allocated.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void ReverseSubSequence(long p1, long p2,
                        char* s, char* r)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Reverse and complement a fragment of DNA from p1 to p2 in the input sequence.
Output sequence has been previously allocated.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)

</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: FetchSequence                                                *
*                                                                        *
*   Reverse and complement DNA sequences (upper and lower case)          *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: FetchSequence.c,v 1.5 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Complement a nucleotide */
int complement(int c)
{
  switch (c) {
  case 'A':
	return('T');
  case 'C':
	return('G');
  case 'G':
	return('C');
  case 'T':
	return('A');
  default:
	return('N');
  }
}

/* Translate into upper letters and reverse/complement a DNA sequence */
/* s is the input and r is the output (reverse) */
long FetchSequence(char *s, char* r)
{
  long i,j;
  long l;
  
  /* Length of input sequence */
  l = strlen(s);
  
  /* Scan input sequence, producing the reversed and complemented output */
  /* Run from both ends of input sequence in a parallel way */
  for (i = 0, j = l-1; i <= j; i++, j--)
    {    
      /* Upper case */
      if (s[i] > 96)
		s[i] = s[i] - 32;
      if (s[j] > 96)
		s[j] = s[j] - 32;
	  
      /* Reverse(i,j) and complement */
      r[i]=complement(s[j]);
      r[j]=complement(s[i]);
    }
  
  r[l] = '\0';
  
  return (l);
}

/* Reverse a split in the original sequence (p1,p2) */
void ReverseSubSequence(long p1, long p2, char* s, char* r)
{
  long i,j;
  long l;
  
  /* Length of the input subsequence (fragment) */
  l = p2 - p1 + 1;
  
  /* Scan input fragment, producing the reversed and complemented output */
  for (i = p1, j = p1 + (l-1); i <= j; i++, j--)
    {    
      /* Reverse */
      r[i-p1]=complement(s[j]);
      r[j-p1]=complement(s[i]);
    }
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>genamic.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Assembling the best gene from an input set of exons by using the algorithm
<i>genamic</i> which is based on dynammic programming techniques. The best
gene is the series of linked exons which have the highest sum of scores respecting
the allowed rules (gene model). Optimal result is guaranteed. Exons must be
sorted by acceptor (left, minor) position and within genamic, for every
assembling rule (class), exons are also sorted by donor (right, major)
position. The goal is to assemble the best gene finished with every exon and
then, return the highest score produced gene. Essentially, for every exon
in the input, there are 3 possible assemblings: remain alone, join to the
gene assembled to the previous input exon or join to the best gene that
finishes between the previous input exon and it. Having acceptor and
donor sorting functions, every exon (and the associated gene finishing
with it) is used only once, and therefore, genamic is a linear time algorithm
(respect to the number of input exons). <font color="red">Annotations
or evidences may be included among the predicted exons. Group field is
then used to allow the mix between ab initio and evidence exons or
to force that only exons having same group can be joined using a blocked
rule. To block a rule, use the block keyword in the selected rule of the
gene model.
</font>
</font></div><font size="2" face="arial black">
</font></td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void genamic(exonGFF* E,
             long nExons,
             packGenes* pg,
             gparam* gp)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
genamic processing:
<br>
<ul>
<li> Prepare reverse exons to be used.
</li><li> Sorting by donor the input set of exons.
</li><li> For every exon, look up the dictionary to get the identifier of type.
</li><li> For every class in which this exon is in the downstream part, get
the temporary best gene according to class and frame, right now:
<ul>
<li> Checking maximum/minimum distances
</li><li> Updating best temporary gene between previous and current exon
</li><li> Assembling best temporary gene and exon, checking groups
</li><li> Updating best gene pointer
</li></ul>
</li><li> Restore reverse exons.
</li></ul>
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)

</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: genamic                                                      *
*                                                                        *
*   Assembling genes from the input set of exons                         *
*                                                                        *
*   This file is part of the geneid 1.4 Distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: genamic.c,v 1.20 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Complete gene prediction (sites and exons) or only assembling */
extern int GENEID;
extern int RSS;
extern float U12_SPLICE_SCORE_THRESH;
extern float U12_EXON_SCORE_THRESH;

void genamic(exonGFF* E, long nExons, packGenes* pg, gparam* gp)
{
  long i,j,j2;
  short frame,remainder,spliceclass,dclass;
  int h;
  char saux[MAXTYPE];
  int type,etype;
  long MaxDist;
  long MinDist;
  char mess[MAXSTRING];
  int current_exon_is_u12 = 0;
  int thresholdmet = 1;

  /* 0. Starting process ... */
  printMess("-- Running gene assembling (genamic) --");

  /* geneid sends this set of exonsGFF together with the Ga and d-array*/
  sprintf(mess,"%ld exons GFF received from geneid",nExons);
  printMess(mess);

  /* Frame/remainder of reverse-strand exons must be exchanged */
  if (GENEID)
    {
      /* Exons from the current fragment of sequence */
      SwitchFrames(E,nExons);
	  
      /* Exons from the last fragment of sequence */
      SwitchFramesDa(pg,gp->nclass);
    }
  else
    {
      /* GENAMIC processing only: option -O */
      /* Exons from the current fragment of sequence */
      SwitchFrames(E,nExons);
    }
  
  /* 1. Create a set of sorted by donor array of pointer to exons */
  printMess("Sorting exons by donor...");
  
  /* Build a set of sorting exons by donor functions */
  BuildSort(gp->D, gp->nc, gp->ne, 
	    gp->UC, gp->DE, gp->nclass, 
	    pg->km, pg->d, E, nExons);
  
  /* 2. Genamic Algorithm in linear time (size of input) */
  printMess("Assembling Genes...");

  /* For every exon verify non-blocking and distances well defined */
  /* and after this, it might be assemble with the best gene computed */
  for(i=0; i< nExons; i++)
    {
      /* What is the type of this exon? */
      if (strcmp((E+i)->Type,"")){
	saux[0]='\0';
	strcpy (saux, (E+i)->Type);
	strcat (saux, &((E+i)->Strand));
	type = getkeyDict(gp->D,saux);
	frame = (E+i)->Frame;      
	(E+i)->PreviousExon = pg->Ghost;
	(E+i)->GeneScore = (E+i)->Score;
	current_exon_is_u12 = 0;
	spliceclass = (E+i)->Acceptor->class;
	if (!strcmp((E+i)->Type,sEND) || !strcmp((E+i)->Type,sBEGIN)|| !strcmp((E+i)->Type,sSINGLE)){
	  current_exon_is_u12 = 0;
	}else{ 
	  if ((E+i)->Acceptor->class == U2){
	    current_exon_is_u12 = 0;
	  } else { 
	    if (((E+i)->Acceptor->class == U12gtag)||((E+i)->Acceptor->class == U12atac)){
	      current_exon_is_u12 = 1;
	    }
	  }
	}
	if (type != NOTFOUND)
	  {
	    /* For every equivalent class building the best gene ending with it */
	    for(h=0; h < gp->ne[type]; h++)
	      {
		etype = gp->DE[type][h];
		j = pg->je[etype];
		MaxDist = gp->Md[etype];
		MinDist = gp->md[etype];
		thresholdmet = 1;			  

		/* Checking maximum distance allowed requirement */
		if ((MaxDist != INFI) &&
		    (pg->Ga[etype][frame][spliceclass]->Strand !='*') &&
		    (pg->Ga[etype][frame][spliceclass]->Donor->Position 
		     + 
		     pg->Ga[etype][frame][spliceclass]->offset2) 
		    < 
		    ((E+i)->Acceptor->Position + (E+i)->offset1)
		    + ((E+i)->evidence - pg->Ga[etype][frame][spliceclass]->evidence)
		    - MaxDist) 
		  {
		    /* loop backward searching another best gene matching MAX distance */
		    pg->Ga[etype][frame][spliceclass] = pg->Ghost; 
		    j2 = j-1;
		    while (j2>=0 && j2 < pg->km[etype]  && 
			   ((pg->d[etype][j2]->Donor->Position 
			     + pg->d[etype][j2]->offset2)
			    >= 
			    ((E+i)->Acceptor->Position + (E+i)->offset1)
			    + ((E+i)->evidence - pg->d[etype][j2]->evidence)
			    - MaxDist))
		      {
			remainder = pg->d[etype][j2]->Remainder;
			dclass = pg->d[etype][j2]->Donor->class;

			if ((pg->d[etype][j2]->GeneScore > 
			     pg->Ga[etype][remainder][dclass] -> GeneScore)
			    ){
			  pg->Ga[etype][remainder][dclass] = pg->d[etype][j2];
			}
			j2--;
		      }
		  }
			  
		/* Loop forward: One scan over each donor-sort array */
		/* while minimum distance allowed requirement is OK */
		/* Update best partial genes between current and previous exon */
		while(j < pg->km[etype] &&
		      ((pg->d[etype][j]->Donor->Position 
			+ pg->d[etype][j]->offset2)
		       <= 
		       ((E+i)->Acceptor->Position + (E+i)->offset1) 
		       + ((E+i)->evidence - pg->d[etype][j]->evidence)
		       - MinDist)
		      )
		  {
		    remainder = pg->d[etype][j]->Remainder;
		    dclass = pg->d[etype][j]->Donor->class;
		    if ((frame == remainder && spliceclass == dclass &&
			 ((pg->d[etype][j]->Donor->Position 
			   + pg->d[etype][j]->offset2)
			  < 
			  ((E+i)->Acceptor->Position + (E+i)->offset1)
			  + ((E+i)->evidence - pg->d[etype][j]->evidence) 
			  - MaxDist))
			)
		      {
			/* Skip this exon because max distance not ok */
		      }
		    else
		      {
			if (pg->d[etype][j]->GeneScore > pg->Ga[etype][remainder][dclass]->GeneScore) 
			  {
			    pg->Ga[etype][remainder][dclass] = pg->d[etype][j];
			  }
		      }
		    j++;
		  }
		pg->je[etype] = j;

		/* Assembling the exon with the best compatible gene before it */
		/* Verify group rules if there are evidence exons (annotations) */
		if (current_exon_is_u12){
		  if (pg->Ga[etype][frame][spliceclass]->Donor->class != U2){				  
		    if((((pg->Ga[etype][frame][spliceclass]->Donor->Score + (E+i)->Acceptor->Score) > U12_SPLICE_SCORE_THRESH)
			&&
			((pg->Ga[etype][frame][spliceclass]->Score + (E+i)->Score) > U12_EXON_SCORE_THRESH)
			)
		       ||
		       (
			(E+i)->evidence || pg->Ga[etype][frame][spliceclass]->evidence
			)
		       ){
		      thresholdmet = 1;
		    } else {
		      thresholdmet = 0;
		    }
		  } else {			  
		    thresholdmet = 0;
		  }			  	
		} else {
		  if (pg->Ga[etype][frame][spliceclass]->Donor->class != U2){
		    thresholdmet = 0;
		  }
		}

		if ((!(strcmp(pg->Ga[etype][frame][spliceclass]->Group,(E+i)->Group))
		     || gp->block[etype] == NONBLOCK)
		    &&
		    ((pg->Ga[etype][frame][spliceclass]->GeneScore + (E+i)->Score) > (E+i)->GeneScore)
		    &&
		    (thresholdmet) 
		    )
		  {
			  
		    if (!strcmp((E+i)->Type,sINTRON)||!strcmp((E+i)->Type,sUTRINTRON)||!strcmp((E+i)->Type,sUTR5INTRON)||!strcmp((E+i)->Type,sUTR3INTRON)){			    
		      (E+i)->GeneScore = pg->Ga[etype][frame][spliceclass]->GeneScore + (E+i)->Score;
		      (E+i)->PreviousExon = pg->Ga[etype][frame][spliceclass];
		      (E+i)->lValue = pg->Ga[etype][frame][spliceclass]->lValue;
		      (E+i)->rValue = pg->Ga[etype][frame][spliceclass]->rValue;
		    }else
		      {if (RSS && ((E+i)->Donor->Position == (E+i)->Acceptor->Position -1)){
			  (E+i)->GeneScore = pg->Ga[etype][frame][spliceclass]->GeneScore + (E+i)->Score;
			  (E+i)->PreviousExon = pg->Ga[etype][frame][spliceclass];
			  (E+i)->Frame = pg->Ga[etype][frame][spliceclass]->Frame;
			  (E+i)->Remainder = pg->Ga[etype][frame][spliceclass]->Remainder;
			  (E+i)->lValue = pg->Ga[etype][frame][spliceclass]->lValue;
			  (E+i)->rValue = pg->Ga[etype][frame][spliceclass]->rValue;
			}else{

			 if (((E+i)->Strand == '+') && 
			     ((pg->Ga[etype][frame][spliceclass]->rValue == 1 && (E+i)->lValue == 1)
			      ||
			      (pg->Ga[etype][frame][spliceclass]->rValue == 2 && (E+i)->lValue == 2)
			      ||
			      (pg->Ga[etype][frame][spliceclass]->rValue == 3 && ((E+i)->lValue == 2 || (E+i)->lValue == 3))))
			   {
			     /* FWD: Avoiding building a stop codon */  
			   }
			 else
			   {
			     if (((E+i)->Strand == '-') && 
				 ((pg->Ga[etype][frame][spliceclass]->lValue == 1 && (E+i)->rValue == 1)
				  ||
				  (pg->Ga[etype][frame][spliceclass]->lValue == 2 && (E+i)->rValue == 2)
				  ||
				  ((pg->Ga[etype][frame][spliceclass]->lValue == 2 || pg->Ga[etype][frame][spliceclass]->lValue == 3) && (E+i)->rValue == 3)))
			       {
				 /* RVS: Avoiding building a stop codon */
			       }
			     else
			       {
				 (E+i)->GeneScore = pg->Ga[etype][frame][spliceclass]->GeneScore + (E+i)->Score;
				 (E+i)->PreviousExon = pg->Ga[etype][frame][spliceclass];
			       }
			   }
		       }
		      }
		  }
	      }

	    /* Updating the best gene assembled (final gene) */
	    if ((((E+i)->GeneScore) > (pg->GOptim -> GeneScore))){
	      if (((E+i)->PreviousExon->Strand == '*')&&(!strcmp((E+i)->Type,sINTRON) || !strcmp((E+i)->Type,sUTRINTRON) || !strcmp((E+i)->Type,sUTR5INTRON) || !strcmp((E+i)->Type,sUTR3INTRON))){
	      }else{
		pg->GOptim = (E+i);
	      }
	    }
	  }
      }
    }

  /* 3. Undo the change between frame and remainder */
  if (GENEID)
    {
      /* Exons predicted in the current fragment of sequence */
      SwitchFrames(E,nExons);
	  
      /* Only changing exons predicted in the last fragment of sequence */
      SwitchFramesDb(pg,gp->nclass);
    }
  else
    {
      /* GENAMIC processing only: option -O */
      UndoFrames(E,nExons);
    }
  
  /* Finishing process */
  printMess("-- Finishing gene assembling (genamic) --\n");
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>geneid.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Main program: management and control of geneid data flow.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void main (int argc, char *argv[])
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
geneid main program actions:
<ul>
<li> Initialize accounting structure
</li><li> Read setup options from command line
</li><li> Set ratios (for sites/exons memory allocation) from file size estimation
</li><li> Request memory for main geneid data structures
</li><li> Read parameters file (statistical model to predict genomic elements)
</li><li> [optional]. Read annotations and homology SRs from input file 
</li><li> Read first DNA sequence from input file (more than one allowed)
</li><li> Processing sequence: upper case, reverse and complement
</li><li> Divide sequence into overlapped fragments (length = LENGTHSi) 
</li><li> For every fragment do:
<ul>
<li> Measure G+C content to select the proper isochore 
</li><li> Forward strand predictions: sites, exons (both scored and filtered)
</li><li> Reverse strand predictions: sites, exons (both scored and filtered)
</li><li> Merge forward and reverse predicted exons (and annotations)
</li><li> Integrate external information: evidence and HSPs
</li><li> Sort by left (minor) position the whole set of predicted exons
</li><li> Print genomic elements: sites and exons (selected format)
</li><li> Run genamic algorithm to assemble the best gene possible
</li><li> Save necessary information to go on computing the next fragment
</li><li> Delete the rest of information (to save memory)
</li></ul>
</li><li> Print best prediction: multiple gene output (selected format)
</li></ul>
<br>
There is a partial prediction mode: reading exons directly from input file
and running assembling algorithm (genamic) to display the best gene predicted
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: geneid                                                       *
*                                                                        *
*   geneid main program                                                  *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*     with contributions from:                                           *
*                          Moises  BURSET ALVAREDA                       *
*                          Genis   PARRA FARRE                           *
*                          Xavier  MESSEGUER PEYPOCH                     *
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/* $Id: geneid.c,v 1.27 2011-01-13 11:06:16 talioto Exp $ */

#include "geneid.h"
/* #include <mcheck.h> */

/* geneid setup flags */
int
  /* sites to print */
  SFP=0, SDP=0, SAP=0, STP=0,
  /* exons to print */
  EFP=0, EIP=0, ETP=0, EXP=0, ESP=0, EOP = 0,
  /* introns to print */
  PRINTINT = 0,
  /* Partial or full prediction engine */
  GENAMIC = 1, GENEID = 1, 
  /* Only forward or reverse prediction engine */
  FWD=1, RVS=1,
  /* switch ORF prediction on */
  scanORF = 0,
  /* Input annotations or homology to protein information/reads to UTR prediction */
  EVD = 0, SRP = 0, UTR=0,
  /* Output formats */
  GFF = 0, GFF3 = 0, X10 = 0, XML = 0, cDNA = 0, PSEQ = 0, tDNA = 0,
  /* Verbose flag (memory/processing information) */
  BEG=0, VRB=0,
  /* Score for regions not-supported by protein homology */
  NO_SCORE, 
  /* Force single prediction: 1 gene */
  SGE=0,
  /* Detection of PolyPTracts in Acceptors */
  PPT=0,
  /* Detection of BranchPoints in Acceptors */
  BP=0,
  /* Detection of recursive splice sites */
  RSS=0,
  /* Detection of U12 introns */
  U12=0,
  /* Detection of U12gtag sites (acceptor uses BranchPoint)*/
  U12GTAG=0,
  /* Detection of U12atac sites (acceptor uses BranchPoint)*/
  U12ATAC=0,
  /* Detection of U2gcag sites */
  U2GCAG=0,
  /* Detection of U2gta donor sites */
  U2GTA=0,
  /* Detection of U2gtg donor sites */
  U2GTG=0,
  /* Detection of U2gty donor sites */
  U2GTY=0,
  /* Detection of PolyA Signal */
  PAS=0,
/* Length of flank around exons to subtract background RNA-seq signal */
  BKGD_SUBTRACT_FLANK_LENGTH = 0;


short
  /* Splice classes: the number of compatible splice site combinations used in genamic for joining exons */
  SPLICECLASSES = 1;
 
long
  /* User defined lower limit */
  LOW=0,
  /* User defined upper limit */
  HI=0;

float
  /* Millions of reads mapped */
MRM=15.0;

/* Optional Predicted Gene Prefix */
char  GenePrefix[MAXSTRING]="";
  

/* Increase/decrease exon weight value (exon score) */
float EW = NOVALUE;
float U12EW = 0; 
float EvidenceEW = 0; 
float EvidenceFactor = 1;
float U12_SPLICE_SCORE_THRESH = -1000;
float U12_EXON_SCORE_THRESH = -1000;

/* Detection of recursive splice sites */
float RSSMARKOVSCORE = 0;
float RSSDON = RDT;
float RSSACC = RAT;				  

/* Generic maximum values: sites, exons and backup elements */
long NUMSITES,NUMEXONS,MAXBACKUPSITES,MAXBACKUPEXONS,NUMU12SITES,NUMU12EXONS,NUMU12U12EXONS;

/* Accounting time and results */
account *m;

/************************************************************************
                            geneid MAIN program
************************************************************************/

int main (int argc, char *argv[])
{
  /* DNA sequence data structures */
  FILE* seqfile;
  char* Sequence;
  char* RSequence;
  long  LengthSequence;
  
  /* Current split ends */
  long l1,l2;
  long upperlimit;
  long lowerlimit;
  /* Forward semse data structures */
  packSites* allSites;
  packExons* allExons;
  
  /* Reverse sense data structures */
  packSites* allSites_r;
  packExons* allExons_r;
  
  /* Structures for sorting sites */
  site* donorsites;
  site* acceptorsites;
  site* tssites = NULL;
  site* tesites = NULL;

  /* Table to sort predicted exons by acceptor */
  exonGFF* exons; 
  long nExons;
  
  /* External information: reannotation */
  packExternalInformation* external;
  packEvidence* evidence;
  packHSP* hsp;
  
  /* Best partial predicted genes */
  packGenes* genes;   
  
  /* Dumpster for backup operations between splits */
  packDump* dumpster;
  
  /* Amino acid dictionary (genetic code) */
  dict* dAA;
  
  /* geneid prediction parameters: data structures */
  gparam* gp = NULL;
  gparam** isochores;
 

    
  /* Input Filenames */
  char  SequenceFile[FILENAMELENGTH],
    ExonsFile[FILENAMELENGTH],
    HSPFile[FILENAMELENGTH],
    ParamFile[FILENAMELENGTH]="";
  
  /* Locus sequence name */ 
  char Locus[LOCUSLENGTH];
  char nextLocus[LOCUSLENGTH];
  
  /* Measure of C+G content to select the isochore */
  packGC* GCInfo;
  packGC* GCInfo_r;
  int inigc, endgc;
  float percentGC;
  int currentIsochore;
  int nIsochores; 
  int reading;
  int lastSplit;
  char mess[MAXSTRING];

  
  /* Start memory trace -- for debugging memory leaks */
  /* mtrace(); */

  /** 0. Starting and reading options, parameters and sequence... **/
  nExons = 0;
  evidence = NULL;
  hsp = NULL;
  
  /* 0.a. Previous checkpoint about length in splits and overlapping */
  if (LENGTHSi <= OVERLAP)
    printError("LENGTHSi must be greater than OVERLAP parameter (geneid.h)");
  
  /* 0.b. Initializing stats and time counters */
  m = (account*)InitAcc();  
  
  /* 0.c. Read setup options */
  readargv(argc,argv,ParamFile,SequenceFile,ExonsFile,HSPFile,GenePrefix);
  printRes("\n\n\t\t\t** Running geneid 1.4 2003 geneid@crg.es **\n\n");

  /* 0.d. Prediction of DNA sequence length to request memory */
  LengthSequence = analizeFile(SequenceFile);
  sprintf(mess,"DNA sequence file size = %ld bytes",LengthSequence);
  printMess(mess);
  
  /* 0.e. Computing ratios for every type of signal and exons */
  printMess("Computing Ratios");
  SetRatios(&NUMSITES,
            &NUMEXONS,
            &MAXBACKUPSITES,
            &MAXBACKUPEXONS,
            LengthSequence);

  /* Estimation of memory required to execute geneid */
  if (BEG)
    beggar(LengthSequence);
  /** 1. Allocating main geneid data structures **/
  printMess("Request Memory to Operating System\n");
  
  /* 1.a. Mandatory geneid data structures */
  printMess("Request Memory Sequence\n");
  Sequence      = (char*)         RequestMemorySequence(LengthSequence);
  RSequence     = (char*)         RequestMemorySequence(LengthSequence);
  printMess("Request Memory Sites\n");
  allSites      = (packSites*)    RequestMemorySites();
  allSites_r    = (packSites*)    RequestMemorySites();
  printMess("Request Memory Exons\n");
  allExons      = (packExons*)    RequestMemoryExons();
  allExons_r    = (packExons*)    RequestMemoryExons();
  printMess("Request Memory Sort Exons\n");
  
  exons         = (exonGFF*)      RequestMemorySortExons();
  printMess("Request Memory Sort Sites\n");
  donorsites    = (site*)         RequestMemorySortSites(); /* Temporary structure for sorting donor sites */
  acceptorsites = (site*)         RequestMemorySortSites(); /* Temporary structure for sorting acceptor sites */
  if (UTR){
    tssites = (site*)         RequestMemorySortSites(); /* Temporary structure for sorting acceptor sites */
    tesites = (site*)         RequestMemorySortSites(); /* Temporary structure for sorting acceptor sites */
  }
  printMess("Request Memory Isochores, etc.\n");
  isochores     = (gparam**)      RequestMemoryIsochoresParams(); 
  GCInfo        = (packGC*)       RequestMemoryGC();
  GCInfo_r      = (packGC*)       RequestMemoryGC();
  dAA           = (dict*)         RequestMemoryAaDictionary();
  printMess("Request Memory External\n");
  external      = (packExternalInformation*) RequestMemoryExternalInformation();
  

  /* 1.b. Backup information might be necessary between splits */
  if (LengthSequence > LENGTHSi){
    printMess("Request Memory Dumpster\n");
    dumpster   = (packDump*)     RequestMemoryDumpster();
  }else{
    dumpster = NULL;
  }
  /** 2. Reading statistical model parameters file **/
  printMess("Reading parameters..."); 
  nIsochores = readparam(ParamFile, isochores);
  if (U12){
    if ((!U12GTAG)&&(!U12ATAC)){
      U12GTAG = 0;
      U12ATAC = 0;
    }
  }else{
    U12GTAG = 0;
    U12ATAC = 0;
  }
  /** 1. Allocating genes data structure (after the number of splice classes has been determined **/
  genes = (packGenes*) RequestMemoryGenes();

  /** 3. Starting processing: complete or partial prediction ? **/
  if (GENEID)
    {
      /* A. Predicting signals, exons and genes in DNA sequences */
      /* A.1. Reading external information I: annotations */
      if (EVD)
	{ 
	  printMess("Reading evidence (annotations)...");
	  external->nvExons = 
	    ReadExonsGFF(ExonsFile, external, isochores[0]->D);
	  sprintf(mess,"%ld annotations acquired from file\n", 
		  external->nvExons); 
	  printMess(mess);
	}
	
      /* A.2. Reading external information II: homology information */
      if (SRP)
	{
	  printMess("Reading homology information...");
	  external->nHSPs = ReadHSP(HSPFile, external);
	  sprintf(mess,"%ld HSPs acquired from file",
		  external->nHSPs);
	  printMess(mess); 
	}
	  
      if (EVD || SRP)
	{
	  sprintf(mess,"External information acquired from %ld sequences\n",
		  external->nSequences);
	  printMess(mess); 
	}

      /** A.3. Input DNA sequences (perhaps more than one) **/
      if ((seqfile = fopen(SequenceFile, "rb"))==NULL) 
        printError("The input sequence file can not be accessed");
	  
      /* reading the locusname of sequence (in Fasta format) */
      reading = IniReadSequence(seqfile,Locus);
	  
      while (reading != EOF)
	{		  
          printMess("Loading DNA sequence");
	  reading = ReadSequence(seqfile, Sequence, nextLocus);
		  		  
          /* A.3. Prepare sequence to work on */
          printMess("Processing DNA sequence");
          LengthSequence = FetchSequence(Sequence, RSequence);
	  OutputHeader(Locus, LengthSequence);

	  /* A.4. Prepare external information */
	  if (SRP)
	    {
	      printMess("Select homology information");
	      hsp = (packHSP*) SelectHSP(external, Locus, LengthSequence);
	      if (hsp == NULL)
		sprintf(mess,"No information has been provided for %s\n",
			Locus);
	      else
		sprintf(mess,"Using %ld HSPs in %s\n",
			hsp->nTotalSegments,Locus);
			  
	      printMess(mess); 
	    }

	  if (EVD)
	    {
	      printMess("Select annotations");
	      evidence = (packEvidence*) SelectEvidence(external,Locus);
	      if (evidence == NULL)
		sprintf(mess,"No information has been provided for %s\n",
			Locus);
	      else
		sprintf(mess,"Using %ld annotations in %s\n",
			evidence->nvExons,Locus);
	      printMess(mess);
	    }

	  /* A.5. Processing sequence into several fragments if required */
	  /* l1 is the left end and l2 is the right end in Sequence */
	  /* The arguments HI and LO are converted into lower and upper limit coordinates and l1 and l2 are adjusted */
	  upperlimit = LengthSequence-1;
	  lowerlimit = 0;
		  
	  if ((HI > 0)&&(HI >= LOW)&&(HI < LengthSequence)){
	    upperlimit = HI - 1;
	  }else{ 
	    upperlimit = LengthSequence-1;
	  }
	  if ((LOW > 0)&&(LOW <= upperlimit)){
	    lowerlimit = LOW - 1;
	  }else{lowerlimit = 0;}
	  l1 = lowerlimit;
	  l2 = MIN(l1 + LENGTHSi-1,LengthSequence-1);
	  l2 = MIN(l2,upperlimit);
	  /* Check to see if we are on last split */
	  lastSplit = (l2 == upperlimit);		 		
	  sprintf(mess,"Running on range %ld to %ld\n", 
		  lowerlimit ,upperlimit); 
	  printMess(mess);
	  while((l1 < (upperlimit + 1 - OVERLAP)) || (l1 == 0)|| (l1 == lowerlimit))
	    {
	      /** B.1. Measure G+C content in the current fragment: l1,l2 **/
	      GCScan(Sequence, GCInfo, l1, l2); 
	      GCScan(RSequence, GCInfo_r, LengthSequence-1 - l2,LengthSequence-1 - l1); 

	      /* G+C range: from 0 (l1) to l2 -l1 (l2) */
	      inigc = l1 -l1;
	      endgc = l2 -l1;
	      percentGC = ComputeGC(GCInfo,inigc,endgc); 
	      sprintf(mess,"G+C content in [%ld-%ld] is %f",l1, l2, percentGC);
	      printMess(mess); 
			  
	      /* Choose the isochore to predict sites according to the GC level */
	      currentIsochore = SelectIsochore(percentGC,isochores);
	      gp = isochores[currentIsochore];
	      sprintf(mess,"Selecting isochore %d", currentIsochore+COFFSET);
	      printMess(mess);

	      /* B.2. Prediction of sites and exons construction/filtering */
	      if (FWD) 
		{
		  /* Forward strand predictions */ 
		  sprintf(mess,"Running FWD  %s: %ld - %ld", Locus,l1,l2);
		  printMess(mess);
		  manager(Sequence, LengthSequence, 
			  allSites, allExons, 
			  l1, l2, lowerlimit, upperlimit,
			  FORWARD, 
			  external, hsp, gp,
			  isochores,nIsochores,
			  GCInfo,acceptorsites,donorsites,tssites,tesites);
		}      
	      if (RVS) 
		{
		  /* Reverse strand predictions */ 
		  sprintf(mess,"Running Reverse  %s: %ld - %ld(%ld - %ld)", 
			  Locus, LengthSequence-1 -l2, 
			  LengthSequence-1 -l1,l1,l2);         
		  printMess(mess);
		  manager(RSequence, LengthSequence,
			  allSites_r, allExons_r, 
			  LengthSequence-1 - l2, 
			  LengthSequence-1 - l1,
			  LengthSequence-1 - upperlimit, LengthSequence-1 - lowerlimit,
			  REVERSE, 
			  external, hsp, gp,
			  isochores,nIsochores,
			  GCInfo_r,acceptorsites,donorsites,tssites,tesites);
				  				  
		  /* normalised positions: according to forward sense reading */
		  RecomputePositions(allSites_r, LengthSequence);
				  
		  /* exchange acc and donor sites to preserve Acc < Don */
		  SwitchPositions(allExons_r);
		}

	      /* B.3. Sort all of exons by left (minor) position */
	      if (EVD && evidence != NULL)
		{
		  /* Searching evidence exons in this fragment */
		  printMess("Searching annotations to be used in this fragment");
		  SearchEvidenceExons(external,
				      evidence, 
				      (lastSplit)?l2:l2-OVERLAP);
				  
		  /* Unused annotations: out of range (info) */
		  if (lastSplit)
		    {
		      sprintf(mess,"Leaving out last %ld evidences (out of range)",
			      evidence->nvExons - external->i2vExons);
		      printMess(mess);
		    }
		}
			 
	      nExons = allExons->nExons + allExons_r->nExons;
	      if (EVD && evidence != NULL)
		nExons = nExons + external->ivExons;

	      /* BEGIN artificial exon: + and - */
	      if (l1 == lowerlimit){
		nExons = nExons + 2;
	      }
	      /* END artitificial exon: + and - */
	      if (l2 == upperlimit){
		nExons = nExons + 2;
	      }
/* 	      sprintf(mess,"l1: %ld   ll:%ld   l2: %ld   ul: %ld\n", l1,lowerlimit,l2,upperlimit); */
/* 	      printMess(mess); */
/* 	      /\* B.4. Printing current fragment predictions (sites and exons) *\/ */
/* 	      Output(allSites, allSites_r, allExons, allExons_r,  */
/* 		     exons, nExons, Locus, l1, l2, lowerlimit, Sequence, gp, dAA, GenePrefix);  */

	      sprintf(mess,"Sorting %ld exons\n", nExons);  
	      printMess(mess);
			  
	      /* Merge predicted exons with some evidence exons */
	      SortExons(allExons, allExons_r, 
			external,
			evidence, 
			exons, 
			l1, l2, 
			lowerlimit,
			upperlimit);			  
	      sprintf(mess,"Finished sorting %ld exons\n", nExons);  
	      printMess(mess);
			  
	      /* Next block of annotations to be processed */
	      if (EVD && evidence != NULL)
		SwitchCounters(external);

	      /* B.4. Printing current fragment predictions (sites and exons) */
	      Output(allSites, allSites_r, allExons, allExons_r, 
		     exons, nExons, Locus, l1, l2, lowerlimit, Sequence, gp, dAA, GenePrefix); 

	      /* recompute stats about splice sites and exons */
	      updateTotals(m,allSites,allSites_r,allExons,allExons_r);
			  
	      /* B.5. Calling to genamic for assembling the best gene */ 
	      if (GENAMIC && nExons)
		{

		  genamic(exons, nExons, genes, gp);
				  
		  if (upperlimit - lowerlimit + 1 > LENGTHSi)/*  if (LengthSequence > LENGTHSi) */
		    {
		      /* clean hash table of exons */
		      cleanDumpHash(dumpster->h);
		    } 

		  /* B.6. Backup operations of genes for the next split */
		  if (!lastSplit)
		    {
		      /* backup of unused genes */
		      printMess("Back-up of d-genes");
		      BackupArrayD(genes, l2 - OVERLAP, gp, dumpster);
					  
		      /* back-up best partial genes */
		      printMess("Back-up of best partial genes\n");
		      BackupGenes(genes, gp->nclass, dumpster);
		    }
		}
	      /* Computing new boundaries: next fragment in current sequence */
	      l1 += LENGTHSi - OVERLAP;
	      l2 = MIN(l1 + LENGTHSi -1, upperlimit);
	      lastSplit = (l2 == upperlimit);
	    } /* processing next fragment */
		  
	  /* A.6. Full sequence processed: displaying best predicted gene */
	  if (GENAMIC)
	    {	      
	      /* Printing gene predictions */
	      OutputGene(genes,
			 (EVD && evidence != NULL)? 
			 m->totalExons + evidence->nvExons : 
			 m->totalExons, 
			 Locus, Sequence, gp, dAA, GenePrefix);

	      /* Reset best genes data structures for next input sequence */
	      printMess("Cleaning gene structures and dumpster");
	      cleanGenes(genes,gp->nclass,dumpster);
	    }
		  
	  /* showing global stats about last sequence predicted */
	  OutputStats(Locus);

	  /* Reset evidence temporary counters */
	  if (EVD && evidence != NULL)
	    resetEvidenceCounters(external);

	  cleanAcc(m);
	  strcpy(Locus,nextLocus);
	} /* endwhile(reading): next sequence to be processed... */
    } /*endifgeneid*/
  else
    {
      /* B. Only assembling genes from input exons */
      	  
      /* B.0. Reading DNA sequence to make the translations */
      /* open the Sequence File */
      if ((seqfile = fopen(SequenceFile, "rb"))==NULL) 
        printError("The Sequence file can not be open for read");
      
      printMess("Reading DNA sequence");
      reading = IniReadSequence(seqfile,Locus);
      if (reading != EOF)
	{
	  reading = ReadSequence(seqfile, Sequence, nextLocus);
	  LengthSequence = FetchSequence(Sequence, RSequence);
	}
	  
      /* Header Output */
      OutputHeader(Locus, LengthSequence);
      
      /* B.1. Reading exons in GFF format */
      printMess("Reading exonsGFF from file");
      external->nvExons = 
	ReadExonsGFF(ExonsFile, external, isochores[0]->D);
      sprintf(mess,"%ld exons acquired from file\n", 
	      external->nvExons); 
      printMess(mess);
	  
      if (external->nSequences > 1)
	{
	  sprintf(mess,"Exons in more than one different locus were detected (%ld sequences)\n", external->nSequences);
	  printError(mess);
	}
	  
      if (external->nvExons > 0) 
	{ 
	  /* B.2. Calling to genamic for assembling the best gene */
	  genamic(external->evidence[0]->vExons, 
		  external->evidence[0]->nvExons, 
		  genes, isochores[0]);  
	}
      
      /* B.3. Printing gene predictions */
      OutputGene(genes, external->evidence[0]->nvExons, 
		 Locus, Sequence, isochores[0], dAA, GenePrefix);
    } /* end only gene assembling from exons file */
  

  /* 4. The End */
  OutputTime();  
  
  exit(0);
  return(0);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>GetSitesWithProfile.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Search by signal: prediction of start codons, acceptor splice sites and donor
splice sites by using a Position Weighted Array (a position weight matrix where
every position is a Markov chain instead of a simple nucleotide distribution
function). Predicted signals score must be higher than a fixed cutoff score
depending on the type. The recorded position for predicted signals is:
A from (ATG) for starts, X from XGT for donors and X from AGX for acceptors.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long  GetSitesWithProfile(char* s,
                          profile* p,
                          site* st, 
                          long l1, 
                          long l2) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Scan the input sequence applying the PWA to every fragment candidate to
contain a true signal (length = profile.dimension). Applying the PWA: for
every position i, look for the probability of finding the (i-k..i) oligonucleotide in
this position, being the candidate a real signal, over the probability being
a false signal. In every position, the Markov chain is different, and the core is the set of
consecutive positions where the bias is complete (k fixed nucleotides
with probability 0 or 1, i.e. the characteristic dinucleotide for donors is
GT in the core). If the order of Markov chain is 0 or 1, to look up the Markov string
is done directly, while a loop is required for order higher than 1
(trinucleotides and so on). Candidate regions obtaining a higher than
cutoff score are inserted into the result list (array). Returned the number
of final predicted signals.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: GetSitesWithProfile                                          *
*                                                                        *
*   Signal prediction by using a Position Weighted Array                 *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: GetSitesWithProfile.c,v 1.11 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Function TRANS: char -> integer such that A=0, C=1, G=2 and T/U=2 */
extern int TRANS[];

/* Maximum allowed number of generic sites */
extern long NUMSITES;

long  GetSitesWithProfile(char* s,
                          profile* p,
                          site* st, 
                          long l1, 
                          long l2) 
{
  int i,j;
  float score;
  long ns,is;
  long left,right;
  int index;
  
  /* Final number of predicted signals (that type) */
  ns = 0;
  
  /* 1. Searching sites between beginning of the sequence and p->offset */
  if (!l1)
    {
      for (is = 0; is < p->offset && (ns<NUMSITES); is++)
		{
		  score=0.0;
		  /* Applying part of the profile */
		  for (i=p->offset-is, j=0; i < p->dimension; i++,j++) 
			{
			  /* i is the position inside the region */
			  index = OligoToInt(s+j, p->order+1,5);
			  
			  if (index >= p->dimensionTrans)
				score = score + -INFI;
			  else
				score = score + p->transitionValues[i][index];
			}
        
		  score = p->afactor + (p->bfactor * score);
		  if (score >= p->cutoff) 
			{
			  st[ns].Position = is + p->order;
			  st[ns].Score=score;
			  st[ns].class=U2;
/* 			  strcpy(st[ns].subtype,sU2); */
			  ns++;
			}
		}
    }
  
  /* 2. Normal processing: predicting using the whole profile */
  /* left and right are the true boundaries of prediction */
  left  = MAX(0+p->order, l1 - p->offset);
  right = l2 - p->offset;
  s += left;
  is = 0;     
  /* Case A: Using Markov chain with order 0: PWM */
  if (p->order == 0)
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension) && (is < right- left + 1) && (ns<NUMSITES))
		{ 
		  /* is = 0..right */
		  score=0.0;
		  for (i=0;i<p->dimension;i++)
			{
			  /* i is the position inside the region */
			  index = TRANS[(int)(*(s + i))];
			  if (index >= p->dimensionTrans)
				score = score + -INFI;
			  else
				score = score + p->transitionValues[i][index];
			}
		  
		  score = p->afactor + (p->bfactor * score);
		  if (score >= p->cutoff) 
			{
			  st[ns].Position = left + is + p->offset;
			  st[ns].Score=score;
			  st[ns].class=U2;
/* 			  strcpy(st[ns].subtype,sU2); */
			  ns++;
			}
		  is++;
		  s++;
		}
    }
  /* case B: Using Markov chain with order 1: dinucleotides */
  else if (p->order == 1)
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension) && (is < right- left + 1) && (ns<NUMSITES))
		{ 
		  /* is = 0..right */
		  score=0.0;
		  for (i=0;i<p->dimension;i++)
			{
			  /* i is the position inside the region */
			  index = 5*TRANS[(int)(*(s + i -1))] + TRANS[(int)(*(s + i))];
			  if (index >= p->dimensionTrans)
				score = score + -INFI;
			  else
				score = score + p->transitionValues[i][index];
			}
		  
		  score = p->afactor + (p->bfactor * score);
		  if (score >= p->cutoff) 
			{
			  st[ns].Position = left + is + p->offset;
			  st[ns].Score=score;
			  st[ns].class=U2;
/* 			  strcpy(st[ns].subtype,sU2); */
			  ns++;
			}
		  is++;
		  s++;
		}
    }
  /* case C: Using Markov chain with order > 1 */
  else
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension) && (is < right- left + 1) && (ns<NUMSITES))
		{ 
		  /* is = 0..right */
		  score=0.0;
		  for (i=0;i<p->dimension;i++)
			{
			  /* i is the position inside the region */
			  /* 5 is used because there are A,C,G,T and N */
			  index = OligoToInt(s + i - p->order, p->order+1,5);

			  if (index >= p->dimensionTrans)
				score = score + -INFI;
			  else
				score = score + p->transitionValues[i][index];
			}
		  
		  score = p->afactor + (p->bfactor * score);
		  if (score >= p->cutoff) 
			{
			  st[ns].Position = left + is + p->offset;
			  st[ns].Score=score;
			  st[ns].class=U2;
/* 			  strcpy(st[ns].subtype,sU2); */
			  ns++;
			}
		  is++;
		  s++;
		}
    }
  
  if (ns >= NUMSITES)
    printError("Too many predicted sites: decrease RSITES parameter");
  
  return(ns);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>GetStopCodons.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Search by signal: prediction of stop codons by using a Position Weighted
Array (a position weight matrix where every position is a Markov chain
instead of a simple nucleotide distribution function). Predicted stops
score must be higher than a fixed cutoff score. For every stop
the recorded position is the last coding nucleotide before the core
TGA|TAG|TAA.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long GetStopCodons(char* s,
                   profile* p,
                   site* sc, 
                   long l1, 
                   long l2) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Scan the input sequence applying the PWA to every fragment candidate to
contain a true signal (length = profile.dimension). Applying the PWA: for
every position i, look for the probability of finding the (i-k..i) oligonucleotide
in this position, being the candidate a real signal, over the probability being
a false signal. In every position, the Markov chain is different, and the core is the set of
consecutive positions where the bias is complete (k fixed nucleotides
with probability 0 or 1). If the order of Markov chain is 0 or 1, to look up the Markov string
is done directly, while a loop is required for order higher than 1
(trinucleotides and so on). Candidate regions obtaining a higher than
cutoff score are inserted into the result list (array).
Before finishing, stop codons at the end of sequence are computed as well
on regions smaller than dimension of the profile.
Returned the number of final predicted stops.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: GetStopCodons                                                *
*                                                                        *
*   Stop codons prediction by using Position Weighted arrays             *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: GetStopCodons.c,v 1.10 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Function TRANS: char -> integer such that A=0, C=1, G=2 and T/U=2 */
extern int TRANS[];

/* Maximum allowed number of generic sites */
extern long NUMSITES;

long GetStopCodons(char* s,
                   profile* p,
                   site* sc, 
                   long l1, 
                   long l2) 
{
  long ns,is;
  float score;
  int i,j;
  
  /* Strings defining Stop codons */
  static char *stop[] =
  {
    "TAA",
    "TAG",
    "TGA"
  };

  char codon[LENGTHCODON+1];
  long left,right;
  int index;
  
  /* Final number of predicted stops */
  ns = 0;
  
  /* 1. Searching sites between beginning of the sequence and p->offset */
  if (!l1)
    {
      for (is = 0; is < p->offset && (ns<NUMSITES); is++)
		{
		  score=0.0;
		  /* Applying part of the profile */
		  for (i=p->offset-is, j=0; i < p->dimension; i++,j++) 
			{
			  /* i is the position inside the region */
			  index = OligoToInt(s+j, p->order+1,5);
			  
			  if (index >= p->dimensionTrans)
				score = score + -INFI;
			  else
				score = score + p->transitionValues[i][index];
			}
		  
		  if (score >= p->cutoff) 
			{
			  sc[ns].Position = is + p->order;
			  sc[ns].Score=score;
			  sc[ns].class=U2;
			  ns++;
			}
		}
    }
  
  /* 2. Normal processing */
  /* left and right are the true boundaries of prediction */
  left  = MAX(0+p->order,l1 - p->offset);
  right = l2 - p->offset;
  s += left;
  is = 0;     
  
  /* Case A: Using Markov chain with order 0: PWM */
  if (p->order==0)
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension) && (is < right - left + 1) && (ns<NUMSITES))  
		{
		  /* The candidate region must contain the STOP in the right position */
		  strncpy(codon,s+p->offset+1,LENGTHCODON);
		  codon[LENGTHCODON]='\0';
		  
		  if (!strcmp(codon,stop[0]) ||
			  !strcmp(codon,stop[1]) ||
			  !strcmp(codon,stop[2])) 
			{
			  score=0.0;
			  for (i=0;i<p->dimension;i++) 
				{
				  /* i is the position inside the region */
				  index = TRANS[(int)(*(s + i))];
				  if (index >= p->dimensionTrans)
					score = score + -INFI;
				  else
					score = score + p->transitionValues[i][index];
				}
			  
			  if (score >= p->cutoff) 
				{
				  /* Position given is last coding position before Stop */ 
				  sc[ns].Position=left + is + p->offset;
				  sc[ns].Score=score;
				  sc[ns].class=U2;
				  ns++;
				}
			} 
		  is++;
		  s++;
		}
    }   
  /* Case B: Using Markov chain with order 1: dinucleotides */
  else if (p->order==1)
    {
      /* discovering splice sites with current profile */
      while (*(s+p->dimension) && (is < right - left + 1) && (ns<NUMSITES))  
		{
		  /* The candidate region must contain the STOP in the right position */
		  strncpy(codon,s+p->offset+1,LENGTHCODON);
		  codon[LENGTHCODON]='\0';
		  
		  if (!strcmp(codon,stop[0]) ||
			  !strcmp(codon,stop[1]) ||
			  !strcmp(codon,stop[2])) 
			{
			  score=0.0;
			  for (i=0;i<p->dimension;i++) 
				{
				  /* i is the position inside the region */
				  index = 5*TRANS[(int)(*(s + i -1))] + TRANS[(int)(*(s + i))];
				  if (index >= p->dimensionTrans)
					score = score + -INFI;
				  else
					score = score + p->transitionValues[i][index];
				}
			  
			  if (score >= p->cutoff) 
				{
				  /* Position given is last coding position before Stop */ 
				  sc[ns].Position=left + is + p->offset;
				  sc[ns].Score=score;
				  sc[ns].class=U2;
				  ns++;
				}
			} 
		  is++;
		  s++;
		}     
    }
  /* case C: Using Markov chain with order > 1 */
  else
    {
	  /* discovering splice sites with current profile */
      while (*(s+p->dimension) && (is < right - left + 1) && (ns<NUMSITES))  
		{
		  /* The candidate region must contain the STOP in the right position */
		  strncpy(codon,s+p->offset+1,LENGTHCODON);
		  codon[LENGTHCODON]='\0';
		  
		  if (!strcmp(codon,stop[0]) ||
			  !strcmp(codon,stop[1]) ||
			  !strcmp(codon,stop[2])) 
			{
			  score=0.0;
			  for (i=0;i<p->dimension;i++) 
				{
				  /* i is the position inside the region */
				  index = OligoToInt(s + i - p->order , p->order+1,5); 
				  if (index >= p->dimensionTrans)
					score = score + -INFI;
				  else
					score = score + p->transitionValues[i][index];
				}
			  
			  if (score >= p->cutoff) 
				{
				  /* Position given is last coding position before Stop */ 
				  sc[ns].Position=left + is + p->offset;
				  sc[ns].Score=score;
				  sc[ns].class=U2;
				  ns++;
				}
			} 
		  is++;
		  s++;
		} 
    }
  
  /* 3. Remaining stops until the end of sequence. Set score to 0 for those */
  if (!(s+p->dimension))
    {
      s=(s-is);
      is+=p->offset;
      
      while (*(s+is) && (ns<NUMSITES))  
		{
		  /* The candidate region must contain the STOP in the right position */
		  strncpy(codon,(s+is),LENGTHCODON);
		  codon[LENGTHCODON]='\0';
		  
		  if (!strcmp(codon,stop[0]) || !strcmp(codon,stop[1]) || !strcmp(codon,stop[2]))
			{
			  /* Position given is last coding position before Stop */
			  sc[ns].Position=is-1;  
			  sc[ns].Score=0;
			  sc[ns].class=U2;
			  ns++;
			} 
		  is++;
		}
    }
  
  if (ns >= NUMSITES)
    printError("Too many predicted sites: decrease RSITES parameter");
  
  return(ns);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>manager.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Control of signal and exon prediction and scoring functions, both in
positive and negative strand processing, in a range (l1,l2). Main parameters
are the input sequence (forward or reverse), length of sequence, coordinates
of the ends of the fragment, the pack of sites and exons to be filled in,
scoring model (isochores) and GC information precomputed before about G+C
content on that split.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void manager(char *Sequence,
             long LengthSequence,
             packSites* allSites,
             packExons* allExons,
             long l1, long l2,
             int Strand, 
             packExternalInformation* external,
             packHSP* hsp,
             gparam* gp,
             gparam** isochores,
             int nIsochores,
             packGC* GCInfo)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
<ul>
<li>
Stablishing limits in the fragment for signal prediction (and therefore
the exon construction, as well) because of the overlapping processing of
fragments in which exons must be predicted following an order and repeated
exons are not allowed. Search by signal: start codons, acceptor and donor
splice sites and stop codons.
</li><li>
Construction of exons: every feasible pair
of left and right signals (specific depending on the exon type) will be
used to build one exon as long as the parameter Max_donor_per_acceptor
(maximum right signals used together with the same left signal to
build different exons) in the current isochore is not reached.
</li><li>
Scoring exons according to the G+C content in the region around every exon.
Due to the pre-processing step done before (packGC), there is no need to scan the
sequence for each exon.
</li></ul>
<br></font><p><font size="2" face="arial black">
NOTE: Reverse prediction implies recomputing signal positions according to
the forward sense of the original sequence (remember they have been predicted
reading the reverse sequence and therefore, having reverse coordinates).
Moreover, left and right signals must be exchanged to preserve the property:
left signal position &lt; right signal position.
</font>
</p></div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: manager                                                      *
*                                                                        *
*   Management of prediction actions: signals, exons and scores          *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/* $Id: manager.c,v 1.15 2011-01-13 11:06:16 talioto Exp $ */

#include "geneid.h"

extern int scanORF;
extern int PAS;
extern int U12GTAG;
extern int U12ATAC;
extern int U2GCAG;
extern int U2GTA;
extern int U2GTG;
extern int U2GTY;
extern int RSS;
extern int GENAMIC;
extern int EFP;
extern int EIP;
extern int ETP;
extern int ESP;
extern int EOP;
extern int EXP;
extern int SRP;
extern int UTR;

extern long NUMSITES,NUMEXONS;

/* Management of splice sites prediction and exon construction/scoring */
void  manager(char *Sequence, 
	      long LengthSequence,
	      packSites* allSites,
	      packExons* allExons,
	      long l1, long l2, long lowerlimit, long upperlimit,
	      int Strand,
	      packExternalInformation* external,
	      packHSP* hsp,
	      gparam* gp,
	      gparam** isochores,
	      int nIsochores,
	      packGC* GCInfo,
	      site* acceptorsites,
	      site* donorsites,
	      site* tssites,
	      site* tesites
	      )
{
  char mess[MAXSTRING];

  /* For sorting sites */
/*   site* acceptorsites;  */
/*   site* donorsites;  */
  long l1a, l1b,
	l2a, l2b,
	l1c, l2c;

  long cutPoint;
 
  /* 0. Define boundaries of splice site prediction
	 according to current split positions and strand selected */
  if (Strand == FORWARD)
    {
      /* Forward sense */
      /* Start codons and Acceptor sites limits */
      l1a = l1;
      l2a = (l2 == upperlimit)? l2 : l2 - OVERLAP;

      /* Donor sites limits */
      l1b = l1;
      l2b = l2;

      /* Stop codon limits */
      l1c = l1;
      l2c = l2;

      /* Terminal/Single exons: */
      /* are allowed if their Stop codon is placed behind cutPoint */
      /* FWD: every stop codon might be used without problems */
      cutPoint = l1;
    }
  else
    {
      /* Reverse sense */
      /* Start codons and Acceptor sites limits */
      l1a = l1;
      l2a = l2;

      /* Donor sites limits */
      l1b = (l1 == lowerlimit)? l1: l1 + OVERLAP;
      l2b = l2;

      /* Stop codon limits */
      l1c = l1;
      l2c = l2;

      /* Terminal/Single exons: */
      /* are allowed if their Stop codon is placed behind cutPoint (RVS) */
      /* RVS: reading from right to left the forward sense sequence */
      cutPoint = (l1 == lowerlimit)? l1 : l1 + OVERLAP;
    }

/*   sprintf(mess,"Strand:%i\nl1a:%ld\nl1b:%ld\nl2a:%ld\nl2b:%ld\nl1c:%ld\nl2c:%ld\ncutPoint:%ld\n",Strand,l1a, l1b,l2a, l2b,l1c, l2c,cutPoint); */
/*   printMess(mess); */

  /* 0. Preprocss HSPs */
  if (SRP){
    ProcessHSPs(l1, l2, Strand, 
		external, hsp);
  }

  /* 1. Predicting splice sites of current split of DNA sequence */ 
  printMess ("Computing sites ...");

  allSites->nStartCodons =
    GetSitesWithProfile(Sequence,gp->StartProfile,allSites->StartCodons,l1a,l2a);
  sprintf(mess, "Start Codons \t\t%8ld", allSites->nStartCodons);
  printRes(mess);
  
  long numAccsites = 0;
  
  allSites->nAcceptorSites =
    BuildAcceptors(Sequence,
		   U2,
		   sU2type,
		   sU2,
		   gp->AcceptorProfile,
		   gp->PolyPTractProfile,
		   gp->BranchPointProfile,
		   allSites->AcceptorSites,
		   l1a,l2a,numAccsites,NUMSITES,Strand,external);
  
  sprintf(mess, "Acceptor Sites \t\t%8ld", allSites->nAcceptorSites - numAccsites);
  numAccsites = allSites->nAcceptorSites;
  printRes(mess);

  if (U12GTAG){ 
	  allSites->nAcceptorSites =
	    BuildU12Acceptors(Sequence,U12gtag,sU12type,
					   sU12gtag,
					   gp->U12gtagAcceptorProfile,
					   gp->U12BranchPointProfile,
					   gp->PolyPTractProfile,
					   allSites->AcceptorSites,
					   l1a,l2a,numAccsites,NUMSITES,Strand,external);

	  sprintf(mess, "U12gtag Acceptor Sites \t%8ld", allSites->nAcceptorSites - numAccsites);
	  numAccsites = allSites->nAcceptorSites;
	  printRes(mess);
  }
  if (U12ATAC){ 
	  allSites->nAcceptorSites =
	    BuildU12Acceptors(Sequence,U12atac,sU12type,
				 	   sU12atac,
					   gp->U12atacAcceptorProfile,
					   gp->U12BranchPointProfile,
					   gp->PolyPTractProfile,
					   allSites->AcceptorSites,
					   l1a,l2a,numAccsites,NUMSITES,Strand,external);

	  sprintf(mess, "U12atac Acceptor Sites \t%8ld", allSites->nAcceptorSites - numAccsites);
	  numAccsites = allSites->nAcceptorSites;
	  printRes(mess);
  }  

  long numDonsites = 0;

  allSites->nDonorSites =
    /* BuildDonors(Sequence,U2,sU2type,sU2, gp->DonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES); */
    BuildDonors(Sequence,U2,sU2type,sU2, gp->DonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES,Strand,external);
  sprintf (mess,"Donor Sites \t\t%8ld", allSites->nDonorSites);
  numDonsites = allSites->nDonorSites;
  printRes(mess);

  if (U12GTAG){
	  allSites->nDonorSites =
	    BuildDonors(Sequence,U12gtag,sU12type,sU12gtag, gp->U12gtagDonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES,Strand,external);
	  sprintf (mess,"U12gtag Donor Sites \t%8ld", allSites->nDonorSites - numDonsites);
	  numDonsites = allSites->nDonorSites;
	  printRes(mess);
  }
  if (U12ATAC){
	  allSites->nDonorSites =
	    BuildDonors(Sequence, U12atac,sU12type,sU12atac, gp->U12atacDonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES,Strand,external);
	  sprintf (mess,"U12atac Donor Sites \t%8ld", allSites->nDonorSites - numDonsites);
	  numDonsites = allSites->nDonorSites;
	  printRes(mess);
  }
  if (U2GCAG){
	  allSites->nDonorSites =
	    BuildDonors(Sequence,U2, sU2type,sU2gcag, gp->U2gcagDonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES,Strand,external);
	  sprintf (mess,"U2gcag Donor Sites \t%8ld", allSites->nDonorSites - numDonsites);
	  numDonsites = allSites->nDonorSites;
	  printRes(mess);
  }  
  if (U2GTA){
	  allSites->nDonorSites =
    	BuildDonors(Sequence,U2,sU2type,sU2gta, gp->U2gtaDonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES,Strand,external);
	  sprintf (mess,"U2gta Donor Sites \t%8ld", allSites->nDonorSites - numDonsites);
	  numDonsites = allSites->nDonorSites;
	  printRes(mess);
  }  
  if (U2GTG){
	  allSites->nDonorSites =
    	BuildDonors(Sequence,U2,sU2type,sU2gtg, gp->U2gtgDonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES,Strand,external);
	  sprintf (mess,"U2gtg Donor Sites \t%8ld", allSites->nDonorSites - numDonsites);
	  numDonsites = allSites->nDonorSites;
	  printRes(mess);
  }  
  if (U2GTY){
	  allSites->nDonorSites =
    	BuildDonors(Sequence,U2,sU2type,sU2gty, gp->U2gtyDonorProfile,allSites->DonorSites,l1b,l2b,numDonsites,NUMSITES,Strand,external);
	  sprintf (mess,"U2gty Donor Sites \t%8ld", allSites->nDonorSites - numDonsites);
	  numDonsites = allSites->nDonorSites;
	  printRes(mess);
  }  

  allSites->nStopCodons =
	GetStopCodons(Sequence,gp->StopProfile, allSites->StopCodons,l1c,l2c);
  sprintf (mess,"Stop Codons \t\t%8ld", allSites->nStopCodons);
  printRes(mess);
  
  if ( U12GTAG || U12ATAC || U2GCAG || U2GTA || U2GTG || U2GTY ){
    /* Predicted sites must be sorted by position */
    printMess ("Sorting Donor and Acceptor sites ...");
    SortSites(allSites->DonorSites,allSites->nDonorSites,donorsites,l1b,l2b);
    SortSites(allSites->AcceptorSites,allSites->nAcceptorSites,acceptorsites,l1a,l2a);
  }
  allSites->nTS=0;
  allSites->nTE=0;
  if (UTR){
    allSites->nTS =
      GetTSS(allSites->TS,allSites->AcceptorSites, allSites->nAcceptorSites, external,hsp,Strand,LengthSequence,l1,l2);
    sprintf(mess, "TS \t\t\t%8ld", allSites->nTS);
    printRes(mess);
    long numTE = 0;
    if(PAS){allSites->nTE =
	GetSitesWithProfile(Sequence,gp->PolyASignalProfile,allSites->TE,l1,l2);
      sprintf(mess, "PolyA Signals \t\t%8ld", allSites->nTE);
      numTE = allSites->nTE;
      printRes(mess);
    }
    allSites->nTE =
      GetTES(allSites->TE,allSites->DonorSites, allSites->nDonorSites,external,hsp,Strand,LengthSequence,l1,l2,numTE);
    sprintf(mess, "TE \t\t\t%8ld", allSites->nTE);
    printRes(mess);
  }

  /* Total number of predicted splice sites in this strand */
  allSites->nSites =
	allSites->nStartCodons +
	allSites->nAcceptorSites +
	allSites->nDonorSites +	
	allSites->nStopCodons + 
        allSites->nTS +
        allSites->nTE;

  sprintf(mess,"---------\t\t%8ld", allSites->nSites);
  printRes(mess);
  

  if ( UTR ){
    /* Predicted sites must be sorted by position */
    printMess ("Sorting TSS/TES sites ...");
    SortSites(allSites->TS,allSites->nTS,tssites,l1,l2);
    SortSites(allSites->TE,allSites->nTE,tesites,l1,l2);
  }
  if (GENAMIC || (!GENAMIC && (EFP || EIP || ETP || ESP || EOP || EXP))){
    /* 2. Building exons with splice sites predicted before */ 
    printMess ("Computing exons ...");   
  

    allExons->nInitialExons =
      BuildInitialExons(allSites->StartCodons,allSites->nStartCodons,
			allSites->DonorSites,allSites->nDonorSites,
			allSites->StopCodons,allSites->nStopCodons,
			gp->MaxDonors,sFIRST,Sequence,
			allExons->InitialExons,NUMEXONS);
    sprintf(mess,"Initial Exons \t\t%8ld", allExons->nInitialExons);
    printRes(mess); 

    allExons->nInternalExons =
      BuildInternalExons(allSites->AcceptorSites,allSites->nAcceptorSites,
			 allSites->DonorSites,allSites->nDonorSites,
			 allSites->StopCodons,allSites->nStopCodons,
			 gp->MaxDonors,sINTERNAL,Sequence,
			 allExons->InternalExons,NUMEXONS);
    sprintf(mess,"Internal Exons \t\t%8ld", allExons->nInternalExons);
    printRes(mess); 

    if (RSS){
      allExons->nZeroLengthExons =
	BuildZeroLengthExons(allSites->AcceptorSites,allSites->nAcceptorSites,
			     allSites->DonorSites,allSites->nDonorSites,
			     allSites->StopCodons,allSites->nStopCodons,
			     gp->MaxDonors,sZEROLENGTH,Sequence,
			     allExons->ZeroLengthExons,NUMEXONS);
      sprintf(mess,"Zero-Length Exons \t%8ld", allExons->nZeroLengthExons);
      printRes(mess); 
    }
    allExons->nTerminalExons =
      BuildTerminalExons(allSites->AcceptorSites,allSites->nAcceptorSites,
			 allSites->StopCodons,allSites->nStopCodons,
			 LengthSequence,cutPoint,sTERMINAL,Sequence,
			 allExons->TerminalExons,NUMEXONS);
    sprintf(mess,"Terminal Exons \t\t%8ld", allExons->nTerminalExons);
    printRes(mess); 
  
    allExons->nSingles =
      BuildSingles(allSites->StartCodons,allSites->nStartCodons,
		   allSites->StopCodons,allSites->nStopCodons,
		   cutPoint, Sequence,
		   allExons->Singles);
    sprintf(mess,"Single genes \t\t%8ld", allExons->nSingles);
    printRes(mess); 
    
    if (UTR){
      allExons->nUtrInitialExons =
	BuildUTRExons(allSites->TS,allSites->nTS,
		      allSites->DonorSites,allSites->nDonorSites,
		      MAXUTRDONORS,MAXUTREXONLENGTH,cutPoint,sUTRFIRST,
		      allExons->UtrInitialExons,NUMEXONS);
      sprintf(mess,"UTR Initial Exons \t%8ld", allExons->nUtrInitialExons);
      printRes(mess);

      allExons->nUtrInitialHalfExons =
	BuildUTRExons(allSites->TS,allSites->nTS,
		      allSites->StartCodons,allSites->nStartCodons,
		      MAXUTRDONORS,MAXUTREXONLENGTH,cutPoint,sUTRFIRSTHALF,
		      allExons->UtrInitialHalfExons,NUMEXONS);
      sprintf(mess,"UTR Initial Half Exons \t%8ld", allExons->nUtrInitialHalfExons);
      printRes(mess);

      allExons->nUtrInternalExons =
	BuildUTRExons(allSites->AcceptorSites,allSites->nAcceptorSites,
		      allSites->DonorSites,allSites->nDonorSites,
		      MAXUTRDONORS,MAXUTREXONLENGTH,cutPoint,sUTRINTERNAL,
		      allExons->UtrInternalExons,NUMEXONS);
      sprintf(mess,"UTR Internal Exons \t%8ld", allExons->nUtrInternalExons);
      printRes(mess); 

      allExons->nUtr5InternalHalfExons =
	BuildUTRExons(allSites->AcceptorSites,allSites->nAcceptorSites,
		      allSites->StartCodons,allSites->nStartCodons,
		      MAXUTRDONORS,MAXUTREXONLENGTH,cutPoint,sUTR5INTERNALHALF,
		      allExons->Utr5InternalHalfExons,NUMEXONS);
      sprintf(mess,"UTR 5' Int. Half Exons \t%8ld", allExons->nUtr5InternalHalfExons);
      printRes(mess);  

      allExons->nUtr3InternalHalfExons =
	BuildUTRExons(allSites->StopCodons,allSites->nStopCodons,
		      allSites->DonorSites,allSites->nDonorSites,
		      MAXUTRDONORS,MAXNMDLENGTH,cutPoint,sUTR3INTERNALHALF,
		      allExons->Utr3InternalHalfExons,NUMEXONS);
      sprintf(mess,"UTR 3' Int. Half Exons \t%8ld", allExons->nUtr3InternalHalfExons);
      printRes(mess);  

      allExons->nUtrTerminalHalfExons =
	BuildUTRExons(allSites->StopCodons,allSites->nStopCodons,
		      allSites->TE,allSites->nTE,
		      MAXUTRDONORS,MAX3UTREXONLENGTH,cutPoint,sUTRTERMINALHALF,
		      allExons->UtrTerminalHalfExons,NUMEXONS);
      sprintf(mess,"UTR Term. Half Exons \t%8ld", allExons->nUtrTerminalHalfExons);
      printRes(mess);   

      allExons->nUtrTerminalExons =
	BuildUTRExons(allSites->AcceptorSites,allSites->nAcceptorSites,
		      allSites->TE,allSites->nTE,
		      MAXUTRDONORS,MAX3UTREXONLENGTH,cutPoint,sUTRTERMINAL,
		      allExons->UtrTerminalExons,NUMEXONS);
      sprintf(mess,"UTR Terminal Exons \t%8ld", allExons->nUtrTerminalExons);
      printRes(mess); 
 
    }

    if (scanORF)
      {
	allExons->nORFs =
	  BuildORFs(allSites->StopCodons,allSites->nStopCodons,
		    allSites->StopCodons,allSites->nStopCodons,
		    cutPoint, Sequence,
		    allExons->ORFs);
	sprintf(mess,"ORFs \t\t\t%8ld", allExons->nORFs);
	printRes(mess); 
      }
    else
      allExons->nORFs = 0;

    /* 3. Scoring and Filtering Exons */
    ScoreExons(Sequence, allExons, 
	       l1, l2, Strand, 
	       external, hsp,
	       isochores,nIsochores,
	       GCInfo);
  
    /* Total number of built exons in this strand */
    allExons->nExons =
      allExons->nInitialExons +
      allExons->nInternalExons +
      allExons->nZeroLengthExons +
      allExons->nTerminalExons +
      allExons->nSingles +
      allExons->nORFs +
      allExons->nUtrInitialExons +
      allExons->nUtrInitialHalfExons +
      allExons->nUtrInternalExons +
      allExons->nUtr5InternalHalfExons +
      allExons->nUtr3InternalHalfExons +
      allExons->nUtrTerminalExons +
      allExons->nUtrTerminalHalfExons;

    sprintf(mess,"---------\t\t%8ld", allExons->nExons);
    printRes(mess); 
  }
}
```

<br></p>
[Back to top](#top)
</details>
</details>

---

<details close>
<summary>output.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Output management: according to the options selected by the user, display the
results, information about processing (if verbose), and errors.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void printMess(char* s)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display information about geneid running (if verbose).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void printRes(char* s)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display information about geneid results and statistics (if verbose).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void printError(char* s)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display errors happened during geneid running (aborted).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void printReadingInfo(char* s)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display number of nucleotides read from input DNA sequence.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void PrintProfile (profile* p, char* signal)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Print Position Weight Array parameters: type, offset, dimension,
Markov order and cutoff.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void OutputHeader(char* locus, long l)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display information about DNA input sequence loaded (length, locus). Output
headers depending on the format selected: GFF, XML or geneid.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void Output(packSites* allSites,
            packSites* allSites_r,
            packExons* allExons,
            packExons* allExons_r,
            exonGFF* exons,
            long nExons,
            char* Locus,
            long l1,
            long l2,
            char* Sequence,
            gparam* gp,
            dict* dAA)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display results in the proper format according to user preferences: sites
and exons (separated strands) and/or the set of predicted (and sorted) exons.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void OutputGene(packGenes* pg,
                long nExons,
                char* Locus,
                char* Sequence,
                gparam* gp,
                dict* dAA)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Output the best predicted genes by calling to CookingGenes routine.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void OutputStats(char* Locus)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display the overall amount of (every type) predicted sites and exons.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void OutputTime()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Display the total time used to process the input sequence (CPU and user time).
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: Output                                                       *
*                                                                        *
*   Management: displaying results                                       *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: Output.c,v 1.20 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"
extern int U12GTAG;
extern int U12ATAC;
extern int VRB;

extern int SFP, SDP, SAP, STP,
           EFP, EIP, ETP, EXP, ESP,EOP,
           FWD, RVS, EVD, UTR,
           GENAMIC, GENEID,
           GFF, GFF3, XML;

extern account *m;

/* Printing messages (information) */
void printMess(char* s)
{
  if (VRB)
    fprintf (stderr, "> %s\n",s);
}

/* Printing stats and results (information) */
void printRes(char* s)
{
  if (VRB)
    fprintf (stderr, "\t%s\n",s);
}

/* Printing error messages */
void printError(char* s)
{
  fprintf(stderr,"Error: %s\n",s);
  exit(1);
}

/* Printing messages (nucleotides read) */
void printReadingInfo(char* s)
{
  if (VRB)
    fprintf (stderr, "%s\n",s);
}

/* Printing messages (parameters read for PWA - signal prediction) */
void PrintProfile (profile* p, char* signal)
{
  char mess[MAXSTRING];

  sprintf(mess, 
		  "Reading... %s:\t%d\t%d\t%d\t(%ld)\t%5.2f", 
		  signal,
		  p->dimension, 
		  p->offset, 
		  p->order,
		  p->dimensionTrans,
		  p->cutoff);
  
  printMess(mess);
}

/* Output: header for results displayed immediately */
void OutputHeader(char* locus, long l)
{
  char* s;
  char mess[MAXSTRING];

  /* 0. Size checkpoint and information */
  if (!l)
     {
	   sprintf(mess,"%s: sequence is empty",locus);     
	   printError(mess);
     }
  else
	{
	  sprintf(mess,"%s: %ld nucleotides\n",locus,l);     
	  printMess(mess);
	}
  
  /* 1. Extract the starting time to display */
  s = ctime(&m->tStart);
  
  /* 2. Output headers: gff, geneid or xml format */
  
  if (GFF3){
    printf("##gff-version 3\n");
  } else {
  	if (GFF)
    printf("## gff-version 2\n");
  }
  
  if (XML)
    {
      /* XML format header */
      printf("<?xml version=\"1.0\" ?>\n");  
      printf("<!DOCTYPE prediction SYSTEM \"geneid.dtd\">\n");
      s[strlen(s)-1] = '\0';  
      printf("<prediction locus=\"%s\" length=\"%ld\" source=\"%s\" date=\"%s\"",
			 locus,l,VERSION,s);
    }   
  else
    {
      /* gff and geneid formats */
      s[strlen(s)-1] = '\n';
      if (GFF3){  
	  	printf("# date %s",s);
      	printf("# source-version: %s -- geneid@crg.es\n",VERSION);
      	printf("##sequence-region %s 1 %ld\n",locus,l);
	  } else {
	  	printf("## date %s",s);
      	printf("## source-version: %s -- geneid@crg.es\n",VERSION);
      	printf("# Sequence %s - Length = %ld bps\n",locus,l);
	  }
    }
}

/* Display some predictions results according to the options selected */
void Output(packSites* allSites,
            packSites* allSites_r,
            packExons* allExons,
            packExons* allExons_r,
            exonGFF* exons,
            long nExons,
            char* Locus,
            long l1,
            long l2,
            long lowerlimit,
            char* Sequence,
            gparam* gp,
            dict* dAA, 
	    char* GenePrefix)
{
  /* 1. Printing Forward */
  if (FWD)
    {
      printMess("Printing forward selected elements");
	  
      /* sites */
      if (SFP) 
		PrintSites(allSites->StartCodons, allSites->nStartCodons,
				   STA, Locus, FORWARD, l1, l2, lowerlimit, Sequence, gp->StartProfile);
      if (SAP){
		PrintSites(allSites->AcceptorSites, allSites->nAcceptorSites,
				   ACC, Locus, FORWARD, l1, l2, lowerlimit, Sequence, gp->AcceptorProfile);
	  }
      if (SDP){
		PrintSites(allSites->DonorSites, allSites->nDonorSites,
				   DON, Locus, FORWARD, l1, l2, lowerlimit, Sequence, gp->DonorProfile);	   
	  }
      if (STP){
		PrintSites(allSites->StopCodons, allSites->nStopCodons,
				   STO, Locus, FORWARD, l1, l2, lowerlimit, Sequence, gp->StopProfile);
      }
      if (UTR && SFP){
		PrintSites(allSites->TS, allSites->nTS,
				   TSS, Locus, FORWARD, l1, l2, lowerlimit, Sequence, gp->DonorProfile);
      }
      if (UTR && STP){
		PrintSites(allSites->TE, allSites->nTE,
				   TES, Locus, FORWARD, l1, l2, lowerlimit, Sequence, gp->AcceptorProfile);
      }
      /* exons */
      if (EFP){
		PrintExons(allExons->InitialExons,allExons->nInitialExons,
				   FIRST, Locus, l1, l2, Sequence, dAA, GenePrefix);
      }
	  if (EIP){
		PrintExons(allExons->InternalExons,allExons->nInternalExons,
				   INTERNAL, Locus, l1, l2, Sequence, dAA, GenePrefix);
		PrintExons(allExons->ZeroLengthExons,allExons->nZeroLengthExons,
				   ZEROLENGTH, Locus, l1, l2, Sequence, dAA, GenePrefix);
      }
	  if (ETP){
		PrintExons(allExons->TerminalExons,allExons->nTerminalExons,
				   TERMINAL, Locus, l1, l2, Sequence, dAA, GenePrefix);
      }
	  if (ESP)
		PrintExons(allExons->Singles,allExons->nSingles,
				   SINGLE, Locus, l1, l2, Sequence, dAA, GenePrefix);
      if (EOP)
		PrintExons(allExons->ORFs,allExons->nORFs,
				   ORF, Locus, l1, l2, Sequence, dAA, GenePrefix);
    }
  
  /* 2. Printing Reverse */
  if (RVS)
    {
      printMess("Printing reverse selected elements\n");
	  
      /* sites */ 
      if (SFP)
		PrintSites(allSites_r->StartCodons,allSites_r->nStartCodons,STA,
				   Locus,REVERSE, l1, l2, lowerlimit, Sequence, gp->StartProfile);
      if (SAP){
		PrintSites(allSites_r->AcceptorSites, allSites_r->nAcceptorSites,
				   ACC, Locus, REVERSE, l1, l2, lowerlimit, Sequence, gp->AcceptorProfile);
	  }
      if (SDP){
		PrintSites(allSites_r->DonorSites, allSites_r->nDonorSites,
				   DON, Locus, REVERSE, l1, l2, lowerlimit, Sequence, gp->DonorProfile);
	  }
      if (STP){
		PrintSites(allSites_r->StopCodons,allSites_r->nStopCodons,STO,
				   Locus,REVERSE, l1, l2, lowerlimit, Sequence, gp->StopProfile);
      }
      if (UTR && SFP){
		PrintSites(allSites_r->TS, allSites_r->nTS,
				   TSS, Locus, REVERSE, l1, l2, lowerlimit, Sequence, gp->StartProfile);
      }
      if (UTR && STP){
		PrintSites(allSites_r->TE, allSites_r->nTE,
				   TES, Locus, REVERSE, l1, l2, lowerlimit, Sequence, gp->StopProfile);
      }
      /* exons */
      if (EFP){
		PrintExons(allExons_r->InitialExons,allExons_r->nInitialExons,
				   FIRST, Locus, l1, l2, Sequence, dAA, GenePrefix);
      }
	  if (EIP){
		PrintExons(allExons_r->InternalExons,allExons_r->nInternalExons,
				   INTERNAL, Locus, l1, l2, Sequence, dAA, GenePrefix);
		PrintExons(allExons_r->ZeroLengthExons,allExons_r->nZeroLengthExons,
				   ZEROLENGTH, Locus, l1, l2, Sequence, dAA, GenePrefix);
      }
	  if (ETP){
		PrintExons(allExons_r->TerminalExons,allExons_r->nTerminalExons,
				   TERMINAL, Locus, l1, l2, Sequence, dAA, GenePrefix);
      }
      if (ESP)
		PrintExons(allExons_r->Singles,allExons_r->nSingles,
				   SINGLE, Locus, l1, l2, Sequence, dAA, GenePrefix);
      if (EOP)
		PrintExons(allExons_r->ORFs,allExons_r->nORFs,
				   ORF, Locus, l1, l2, Sequence, dAA, GenePrefix);
    }
  
  /* 3. Print all exons */
  if (EXP) 
    {
      printMess("Printing all predicted Exons of current split\n");   
      PrintExons(exons, nExons, FIRST + INTERNAL + TERMINAL + SINGLE + ORF, 
				 Locus, l1, l2, Sequence, dAA, GenePrefix);
    }
}

/* Print best genes using selected format */
void OutputGene(packGenes* pg,
                long nExons,
                char* Locus,
                char* Sequence,
                gparam* gp,
                dict* dAA,
		char* GenePrefix)
{
  /* Retrieving the best predicted genes recursively */
  if (nExons>0)
    {
      printMess("Recovering gene-solution...");
      CookingGenes(pg->GOptim, Locus, Sequence, gp, dAA, GenePrefix);
      if (XML)
		printf("</prediction>\n");
    }
  else
	if (XML)
	  printf(" genes=\"0\" score =\"0.00\">\n</prediction>\n");	
}

/* Display information about stats of predicted sites and exons */
void OutputStats(char* Locus)
{
  char mess[MAXSTRING];
  
  if (GENEID)
    {
      sprintf(mess,"\n\tStats (Sequence %s)",Locus);
      printRes(mess);
      
      printRes("___________________________________________________________________________________________________________\n");
	  
      sprintf(mess,"%8s\t%8s\t%8s\t%8s\t%8s\t%8s\t%8s",
	      sFIRST,sINTERNAL,sTERMINAL,sSINGLE,sORF,sZEROLENGTH,"UTR");
      
      printRes(mess);
      printRes("___________________________________________________________________________________________________________\n");
	  
      sprintf(mess,"%8ld\t%8ld\t%8ld\t%8ld\t%8ld\t%8ld\t%8ld\n",      
	      m->first, 
	      m->internal, 
	      m->terminal,
	      m->single,
	      m->orf,
	      m->zle,
	      m->utr); 
      printRes(mess);
	  
      sprintf(mess,"%8ld\t%8ld\t%8ld\t%8ld\t%8ld\t%8ld\t%8ld\n",      
	      m->first_r, 
	      m->internal_r, 
	      m->terminal_r,
	      m->single_r,
	      m->orf_r,
	      m->zle_r,
	      m->utr_r);      
      printRes(mess);
	  
      sprintf(mess,"TOTAL: %ld predicted exons\n",
			  m->totalExons);
      
      printRes(mess);
    }
}

/* Computing running time by using accounting information */
void OutputTime()
{
  time_t tEnd;
  int t;
  float caux;
  char mess[MAXSTRING];

  /* Final time */
  /* Real time */
  (void) time(&tEnd);
  /* CPU time */
  caux = (float)clock() / (float)CLOCKS_PER_SEC;

  t = (int) tEnd - m->tStart;

  /* Correction */
  if (t < caux)
    t++;

  printRes("___________________________________________________________________________________________________________\n");
  
  sprintf(mess,"CPU time: \t%.3f secs",caux);
  printRes(mess);
  
  sprintf(mess,"Total time: \t%d secs(%.2f mins)\n\n",t,(float)t/MINUTE);
  printRes(mess);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>PrintExons.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Output predicted exons, selecting the proper format according to the
setup options and whether the exon is part of a gene (gff/xml/geneid)
or not (gff/geneid).
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void PrintExon(exonGFF *e, char Name[], char* s, dict* dAA)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Print a exon, previously translated into amino acids, using the proper
output format taking into account the positions plus offsets (corrections),
if exon is not an annotation.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void PrintExons (exonGFF *e,
                 long ne,
                 int type,
                 char Name[],
                 long l1, long l2,
                 char* Sequence,
                 dict* dAA)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Print a list of exons by using the proper output format.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void PrintGExon(exonGFF *e,
                char Name[],
                char* s,
                dict* dAA,
                long ngen,
                int AA1,
                int AA2,
                int nAA)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Print an exon which is part of a gene (identifer, amino acid positions) in
gff/geneid format. For annotations, type field is different.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void PrintXMLExon(exonGFF *e,
                  char Name[],
                  long ngen,
                  long nExon,
                  int type1,
                  int type2,
                  int nExons) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Print an exon which is part of a gene by using the XML format.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: PrintExons                                                   *
*                                                                        *
*   Formatted printing of predicted exons                                *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: PrintExons.c,v 1.27 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

extern int GFF;
extern int GFF3;
extern int BP;
extern int PPT;
extern int U12;
extern int SRP;
extern int UTR;
extern float EvidenceFactor;
extern float EvidenceEW;
extern float MRM;



/* Print a predicted exon from a list of exons */
void PrintExon(exonGFF *e, char Name[], char* s, dict* dAA, char* GenePrefix)
{
  char sAux[MAXAA];
  char* rs;
  long p1, p2;
  float kb = 1000.000;
  int nAA = 0;
  char attribute[MAXSTRING] = "";
  char tmpstr[MAXSTRING] = "";
/*   char saux[MAXTYPE]; */
/*   char saux2[MAXTYPE]; */
  
  /* Acquiring real positions of exon */
  p1 = e->Acceptor->Position + e->offset1 - COFFSET;
  p2 = e->Donor->Position + e->offset2 - COFFSET;
  
  /* Translation of exon nucleotides into amino acids */
  strcpy(sAux,"\0");
  if((e->Donor->Position >= e->Acceptor->Position)&&(!strcmp(e->Type,sSINGLE)||!strcmp(e->Type,sFIRST)||!strcmp(e->Type,sINTERNAL)||!strcmp(e->Type,sTERMINAL))){
    if (e->Strand == '+')
      /* Translate codons to amino acids */
      nAA = Translate(p1,p2,
		      e->Frame,
		      (3 - e->Remainder)%3,
		      s, dAA, sAux);
    else
      {
	/* Reverse strand exon */
	if ((rs = (char*) calloc(p2-p1+2,sizeof(char))) == NULL)
	  printError("Not enough memory: translating reverse exon");
      
	/* Reversing and complementing the exon sequence */
	ReverseSubSequence(p1, p2, s, rs);
      
	/* Translate codons to aminoacids */
	nAA = Translate(0,p2-p1,
			e->Frame,
			(3 - e->Remainder)%3,
			rs, dAA, sAux);
	free(rs);
      }
  }
  /* According to selected options formatted output */

  if (GFF3)
    {
      if (! e->evidence){
	if (e->Strand == cFORWARD){
	  if (!strcmp(e->Type,sFIRST)){
	    sprintf(tmpstr,";start_score=%1.2f;donor_score=%1.2f;donor=%s",e->Acceptor->Score,e->Donor->Score,e->Donor->subtype);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;acceptor_profile_score=%1.2f;acceptor=%s;donor_score=%1.2f;donor=%s",e->Acceptor->Score,e->Acceptor->ScoreAccProfile,e->Acceptor->subtype,e->Donor->Score,e->Donor->subtype);strcat(attribute,tmpstr);
	    if (PPT){
	      sprintf(tmpstr,";ppt_score=%1.2f;ppt_pos=%i",e->Acceptor->ScorePPT,e->Acceptor->PositionPPT);strcat(attribute,tmpstr);
	    }
	    if ((BP && e->Donor->class == U2)||(e->Acceptor->class != U2)){
	      sprintf(tmpstr,";bp_score=%1.2f;bp_pos=%i",e->Acceptor->ScoreBP,e->Acceptor->PositionBP);strcat(attribute,tmpstr);
	    }
	  }
	  if (!strcmp(e->Type,sTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;acceptor_profile_score=%1.2f;acceptor=%s",e->Acceptor->Score,e->Acceptor->ScoreAccProfile,e->Acceptor->subtype);strcat(attribute,tmpstr);
	    if (PPT){
	      sprintf(tmpstr,";ppt_score=%1.2f;ppt_pos=%i",e->Acceptor->ScorePPT,e->Acceptor->PositionPPT);strcat(attribute,tmpstr);
	    }
	    if ((BP && e->Donor->class == U2)||(e->Acceptor->class != U2)){
	      sprintf(tmpstr,";bp_score=%1.2f;bp_pos=%i",e->Acceptor->ScoreBP,e->Acceptor->PositionBP);strcat(attribute,tmpstr);
	    }
	  }
	  if (!strcmp(e->Type,sSINGLE)){
	    sprintf(tmpstr,";start_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  
	}else{
	  if (!strcmp(e->Type,sFIRST)){
	    sprintf(tmpstr,";start_score=%1.2f;donor_score=%1.2f;donor=%s",e->Donor->Score,e->Acceptor->Score,e->Acceptor->subtype);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;acceptor_profile_score=%1.2f;acceptor=%s;donor_score=%1.2f;donor=%s",e->Donor->Score,e->Donor->ScoreAccProfile,e->Donor->subtype,e->Acceptor->Score,e->Acceptor->subtype);strcat(attribute,tmpstr);
	    if (PPT){
	      sprintf(tmpstr,";ppt_score=%1.2f;ppt_pos=%i",e->Donor->ScorePPT,e->Donor->PositionPPT);strcat(attribute,tmpstr);
	    }
	    if ((BP && e->Donor->class == U2)||(e->Donor->class != U2)){
	      sprintf(tmpstr,";bp_score=%1.2f;bp_pos=%i",e->Donor->ScoreBP,e->Donor->PositionBP);strcat(attribute,tmpstr);
	    }
	  }
	  if (!strcmp(e->Type,sTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;acceptor_profile_score=%1.2f;acceptor=%s",e->Donor->Score,e->Donor->ScoreAccProfile,e->Donor->subtype);strcat(attribute,tmpstr);
	    if (PPT){
	      sprintf(tmpstr,";ppt_score=%1.2f;ppt_pos=%i",e->Donor->ScorePPT,e->Donor->PositionPPT);strcat(attribute,tmpstr);
	    }
	    if ((BP && e->Donor->class == U2)||(e->Donor->class != U2)){
	      sprintf(tmpstr,";bp_score=%1.2f;bp_pos=%i",e->Donor->ScoreBP,e->Donor->PositionBP);strcat(attribute,tmpstr);
	    }
	  }
	  if (!strcmp(e->Type,sSINGLE)){
	    sprintf(tmpstr,";start_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  
	}
	sprintf(tmpstr,";coding_potential=%1.2f",e->PartialScore);strcat(attribute,tmpstr);
	if (SRP){sprintf(tmpstr,";homology_score=%1.2f",e->HSPScore);strcat(attribute,tmpstr);}
	if (UTR){sprintf(tmpstr,";rpkm=%1.2f",((e->R)/((p2 - p1 + 1)/kb))/MRM);strcat(attribute,tmpstr);}
      }
      printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\tID=%s_%s_%ld_%ld%s\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
	      Name,
	      (e->evidence)? EVIDENCE : EXONS,
	      strlen(GenePrefix)>0?"-" : "",
	      GenePrefix,
	      e->Type,
	      (e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
	      (e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
	      (e->Score==MAXSCORE)? 0.0: e->Score,
	      e->Strand,
	      e->Frame,
	      e->Type,
	      Name,
	      (e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
	      (e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
	      attribute);
    }
  else
    {
    if (GFF)
      {
	/* GFF format */
	printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\t%s_%s_%ld_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : EXONS,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,
		e->Type,
		(e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0: e->Score,
		e->Strand,
		e->Frame,
		e->Type,
		Name,
		(e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2 );
      }
    else
      {
	/* Default format */
	printf ("%8s %8ld %8ld\t%5.2f\t%c %hd %hd\t%5.2f\t%5.2f\t%5.2f\t%5.2f\t%d\t%s\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		/* saux2,  */
		e->Type,
		(e->evidence)? e->Acceptor->Position: e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0:e->Score,
		e->Strand,
		e->Frame,
		(3 - e->Remainder)%3,
		e->Acceptor->Score,
		e->Donor->Score,
		e->PartialScore,
		e->HSPScore,
		nAA,
		sAux);
      }
  }
}

/* Print a list of exons of the same type */
void PrintExons (exonGFF *e,
                 long ne,
                 int type,
                 char Name[],
                 long l1, long l2,
                 char* Sequence,
                 dict* dAA,
		 char* GenePrefix)
{
  long i;
  char Type[MAXTYPE];
  char strand;
  
  strand = (ne>0)? e->Strand : 'x'; 
  
  Type[0] = '\0';
  switch(type)
    {
    case FIRST: strcpy(Type,sFIRST);
	  break;
    case INTERNAL:strcpy(Type,sINTERNAL);
      break;
    case ZEROLENGTH:strcpy(Type,sZEROLENGTH);
      break;
    case TERMINAL:strcpy(Type,sTERMINAL);
      break;
    case SINGLE:strcpy(Type,sSINGLE);
      break;  
    case ORF:strcpy(Type,sORF);
      break; 
    case UTRFIRST:strcpy(Type,sUTRFIRST);
      break;   
    case UTRFIRSTHALF:strcpy(Type,sUTRFIRSTHALF);
      break;   
    case UTRINTERNAL:strcpy(Type,sUTRINTERNAL);
      break;   
    case UTR5INTERNALHALF:strcpy(Type,sUTR5INTERNALHALF);
      break;   
    case UTR3INTERNALHALF:strcpy(Type,sUTR3INTERNALHALF);
      break;   
    case UTRTERMINALHALF:strcpy(Type,sUTRTERMINALHALF);
      break;   
    case UTRTERMINAL:strcpy(Type,sUTRTERMINAL);
      break;   
    default: strcpy(Type,sEXON);
      strand = 'x'; 
      break;
    }
  
  /* Output header for the following output */
  printf("# %ss(%c) predicted in sequence %s: [%ld,%ld]\n",
		 Type,
		 strand,
		 Name, l1, l2);
  
  /* Print list of exons (type) predicted in the current fragment */
  for (i=0;i<ne;i++)
    PrintExon((e+i), Name, Sequence, dAA,GenePrefix);   
}

/* Print a predicted exon from a assembled gene: gff/geneid format */
void PrintGCDS(exonGFF *e,
                char Name[],
                char* s,
                dict* dAA,
                long ngen,
                int AA1,
                int AA2,
                int nAA,
		int nExon,
		char* GenePrefix
		)
{
/*   float onekb = 1000; */
  long p1,p2;
  float kb=1000.000;
  p1 = e->Acceptor->Position + e->offset1 - COFFSET;
  p2 = e->Donor->Position + e->offset2 - COFFSET;

  if (e->Donor->Position == e->Acceptor->Position - 1){return;}
  char attribute[MAXSTRING] = "";
  char tmpstr[MAXSTRING] = "";
  /* Acquiring real positions of exon */
  
/*   char mess[MAXSTRING] = ""; */
/* 	      sprintf(mess,"rpkm: %f",e->R); */
/* 	      printMess(mess); */
  if (GFF3)
    {
      
      /* GFF3 format 5_prime_partial=true ???*/
      if (e->five_prime_partial) { strcpy(attribute,";5_prime_partial=true");}
      if (e->three_prime_partial) { strcat(attribute,";3_prime_partial=true");}
      sprintf(tmpstr,";exon_type=%s",e->Type);strcat(attribute,tmpstr);
      if (! e->evidence){
	if (e->Strand == cFORWARD){
	  if (!strcmp(e->Type,sFIRST)){
	    sprintf(tmpstr,";start_score=%1.2f;donor_score=%1.2f",e->Acceptor->Score,e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",e->Acceptor->Score,e->Donor->Score);strcat(attribute,tmpstr);
	    
	  }
	  if (!strcmp(e->Type,sTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sSINGLE)){
	    sprintf(tmpstr,";start_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",e->Acceptor->Score,e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR5INTERNALHALF)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR3INTERNALHALF)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }

	}else{
	  if (!strcmp(e->Type,sFIRST)){
	    sprintf(tmpstr,";start_score=%1.2f;donor_score=%1.2f",e->Donor->Score,e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",e->Donor->Score,e->Acceptor->Score);strcat(attribute,tmpstr); 
	  }
	  if (!strcmp(e->Type,sTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sSINGLE)){
	    sprintf(tmpstr,";start_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",e->Donor->Score,e->Acceptor->Score);strcat(attribute,tmpstr); 
	  }
	  if (!strcmp(e->Type,sUTR5INTERNALHALF)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR3INTERNALHALF)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	}
	if (!strcmp(e->Type,sFIRST)||!strcmp(e->Type,sINTERNAL)||!strcmp(e->Type,sTERMINAL)||!strcmp(e->Type,sSINGLE)){
	  sprintf(tmpstr,";coding_potential=%1.2f",e->PartialScore);strcat(attribute,tmpstr);
	}
	if (SRP){sprintf(tmpstr,";homology_score=%1.2f",e->HSPScore);strcat(attribute,tmpstr);}
/* 	if (UTR){sprintf(tmpstr,";rpk=%1.2f",(exp(e->HSPScore/((e->Donor->Position + e->offset2) - (e->Acceptor->Position + e->offset1) +1))-1) * 1000);strcat(attribute,tmpstr);} */
	if (UTR){sprintf(tmpstr,";rpkm=%1.2f",((e->R)/((p2 - p1 + 1)/kb))/MRM);strcat(attribute,tmpstr);}

      }
      /* It's really not necessary to print out exons unless we can predict UTR exons (leave this commented for now) */
/*       printf ("%s\t%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\tID=exon_%s%s_%ld.%i;Parent=mRNA_%s%s_%ld;type=%s\n", */
/* 	      /\* correct stop codon position, Terminal- & Terminal+ *\/  */
/* 	      Name, */
/* 	      (e->evidence)? EVIDENCE : VERSION,      */
/* 	      "exon", */
/* 	      (e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1, */
/* 	      (e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2, */
/* 	      (e->Score==MAXSCORE)? 0.0:e->Score, */
/* 	      e->Strand, */
/* 	      e->Frame, */
/* 	      GenePrefix, */
/* 	      Name, */
/* 	      ngen, */
/* 	      nExon, */
/* 	      GenePrefix, */
/* 	      Name, */
/* 	      ngen, */
/* 	      e->Type); */
      if (!strcmp(e->Type,sFIRST)||!strcmp(e->Type,sINTERNAL)||!strcmp(e->Type,sTERMINAL)||!strcmp(e->Type,sSINGLE)){
      printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\tID=cds_%s%s%s_%ld;Parent=mRNA_%s%s%s_%ld;Target=%s_predicted_protein_%s%s%s_%ld %d %d%s\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
	      Name,
	      (e->evidence)? EVIDENCE : VERSION,
	      strlen(GenePrefix)>0?"-" : "",
	      GenePrefix,     
	      "CDS",
	      (e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
	      (e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
	      (e->Score==MAXSCORE)? 0.0:e->Score,
	      e->Strand,
	      e->Frame,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen,
	      /*nExon,*/
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen,
	      VERSION,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen,
	      (e->Strand=='+')? nAA-AA2+COFFSET : AA1,
	      (e->Strand=='+')? nAA-AA1+COFFSET : AA2,
	      attribute);
      }else{
	printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\tID=utr_%s%s%s_%ld.%i;Parent=mRNA_%s%s%s_%ld%s\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : VERSION,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,     
		"UTR",
		(e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0:e->Score,
		e->Strand,
		e->Frame,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen,
		nExon,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen,
		attribute);
      }
    }
  else
    {
      if (GFF){
	/* GFF format */
	printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\t%s%s%s_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : VERSION,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,     
		e->Type,
		(e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0:e->Score,
		e->Strand,
		e->Frame,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen);
      } else {
	/* Default format for genes */
	printf ("%8s %8ld %8ld\t%5.2f\t%c %hd %hd\t%5.2f\t%5.2f\t%5.2f\t%5.2f\tAA %3d:%3d %s%s%s_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		e->Type,
		(e->evidence)? e->Acceptor->Position :e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0:e->Score,
		e->Strand,
		e->Frame,
		(3 - e->Remainder)%3,
		e->Acceptor->Score,
		e->Donor->Score,
		e->PartialScore,
		e->HSPScore,
		(e->Strand=='+')? nAA-AA2+COFFSET : AA1,
		(e->Strand=='+')? nAA-AA1+COFFSET : AA2,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen);
      }
    }
}
/* Print a predicted exon from a assembled gene: gff/geneid format */
void PrintGUTR(exonGFF *e,
                char Name[],
                char* s,
                long ngen,
		int nExon,
		char* GenePrefix
		)
{
  if (e->Donor->Position == e->Acceptor->Position - 1){return;}
  long p1,p2;
  float kb=1000.000;
  p1 = e->Acceptor->Position + e->offset1 - COFFSET;
  p2 = e->Donor->Position + e->offset2 - COFFSET;

  char attribute[MAXSTRING] = "";
  char tmpstr[MAXSTRING] = "";
/*   char mess[MAXSTRING] = ""; */
  if (GFF3)
    {
      
      /* GFF3 format 5_prime_partial=true ???*/
      if (e->five_prime_partial) { strcpy(attribute,";5_prime_partial=true");}
      if (e->three_prime_partial) { strcat(attribute,";3_prime_partial=true");}
      sprintf(tmpstr,";exon_type=%s",e->Type);strcat(attribute,tmpstr);
      if (! e->evidence){
	if (e->Strand == cFORWARD){
	  
	  if (!strcmp(e->Type,sUTRFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",e->Acceptor->Score,e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR5INTERNALHALF)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR3INTERNALHALF)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }

	}else{
	  
	  if (!strcmp(e->Type,sUTRFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",e->Donor->Score,e->Acceptor->Score);strcat(attribute,tmpstr); 
	  }
	  if (!strcmp(e->Type,sUTR5INTERNALHALF)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR3INTERNALHALF)){
	    sprintf(tmpstr,";donor_score=%1.2f",e->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",e->Donor->Score);strcat(attribute,tmpstr);
	  }
	}
	if (!strcmp(e->Type,sFIRST)||!strcmp(e->Type,sINTERNAL)||!strcmp(e->Type,sTERMINAL)||!strcmp(e->Type,sSINGLE)){
	  sprintf(tmpstr,";coding_potential=%1.2f",e->PartialScore);strcat(attribute,tmpstr);
	}
	if (SRP){sprintf(tmpstr,";homology_score=%1.2f",e->HSPScore);strcat(attribute,tmpstr);}
	if (UTR){sprintf(tmpstr,";rpkm=%1.2f",((e->R)/((p2 - p1 + 1)/kb))/MRM);strcat(attribute,tmpstr);}

      }

	printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\tID=utr_%s%s%s_%ld.%i;Parent=mRNA_%s%s%s_%ld%s\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : VERSION,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,     
		"UTR",
		(e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0:e->Score,
		e->Strand,
		e->Frame,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen,
		nExon,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen,
		attribute);
      
    }
  else
    {
      if (GFF){
	/* GFF format */
	printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%hd\t%s%s_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : VERSION,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,     
		e->Type,
		(e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0:e->Score,
		e->Strand,
		e->Frame,
		GenePrefix,
		Name,
		ngen);
      } else {
	/* Default format for genes */
	printf ("%8s %8ld %8ld\t%5.2f\t%c %hd %hd\t%5.2f\t%5.2f\t%5.2f\t%5.2f\t%s%s%s_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		e->Type,
		(e->evidence)? e->Acceptor->Position :e->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		(e->Score==MAXSCORE)? 0.0:e->Score,
		e->Strand,
		e->Frame,
		(3 - e->Remainder)%3,
		e->Acceptor->Score,
		e->Donor->Score,
		e->PartialScore,
		e->HSPScore,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen);
      }
    }
}


/* Print a predicted gene from a assembled gene: gff/geneid format */
void PrintGGene(exonGFF *s,
		exonGFF *e,
                char Name[],
                long ngen,
                float score,
		char* GenePrefix)
{
  if (GFF3)
    {
      /* GFF3 format */
      printf ("%s\t%s%s%s\tgene\t%ld\t%ld\t%.2f\t%c\t.\tID=%s%s%s_%ld;Name=%s%s%s_%ld\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
	      Name,
	      (e->evidence)? EVIDENCE : VERSION,
	      strlen(GenePrefix)>0?"-" : "",
	      GenePrefix,     
	      (e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
	      (e->evidence)? s->Donor->Position : s->Donor->Position + s->offset2,
	      score,
	      e->Strand,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen); 
    }
  else
    {
      if (GFF){
	/* GFF format */
	printf ("%s\t%s%s%s\tgene\t%ld\t%ld\t%.2f\t%c\t.\t%s%s%s_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : VERSION,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,     
		(e->evidence)? s->Acceptor->Position : s->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		score,
		e->Strand,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen);
      }
    }
}
/* Print a predicted mRNA from a assembled gene: gff/geneid format */
void PrintGmRNA(exonGFF *s,
		exonGFF *e,
                char Name[],
                long ngen,
                float score,
		char* GenePrefix)
{
  if (GFF3)
    {
		
      /* GFF3 format */
      printf ("%s\t%s%s%s\tmRNA\t%ld\t%ld\t%1.2f\t%c\t.\tID=mRNA_%s%s%s_%ld;Parent=%s%s%s_%ld\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
	      Name,
	      (e->evidence)? EVIDENCE : VERSION,
	      strlen(GenePrefix)>0?"-" : "",
	      GenePrefix,     
	      (e->evidence)? e->Acceptor->Position : e->Acceptor->Position + e->offset1,
	      (e->evidence)? s->Donor->Position : s->Donor->Position + s->offset2,
	      score,
	      e->Strand,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen);
    }
  else
    {
      if (GFF){
	/* GFF format */
	printf ("%s\t%s%s%s\tgene\t%ld\t%ld\t%1.2f\t%c\t.\t%s%s%s_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : VERSION,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,     
		(e->evidence)? s->Acceptor->Position : s->Acceptor->Position + e->offset1,
		(e->evidence)? e->Donor->Position : e->Donor->Position + e->offset2,
		score,
		e->Strand,
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen);
      }
    }
}

/* Print a predicted intron from an assembled gene: gff/geneid format */
void PrintGIntron(exonGFF *d,
		  exonGFF *a,
		  char Name[],
		  long ngen,
		  int numInt,
		  char* GenePrefix,
		  int evidence,
		  float score,
		  char* eType)
{
  char attribute[MAXSTRING] = "";
  char tmpstr[MAXSTRING] = "";
  /* float score = 0.0; */
  char intronType[MAXTYPE]; 
  strcpy(intronType,"U2");
  char intronSubtype[MAXTYPE]; 
  strcpy(intronSubtype,"GT-AG");
  short phase = (3 - d->Remainder)%3;
  /* short phase = MIN(0, 3 - a->Frame); */
  long start = (a->evidence)? a->Acceptor->Position: d->Donor->Position + 1 + d->offset2;
  long end = (a->evidence)? a->Donor->Position: a->Acceptor->Position -1 + a->offset1;

  if (evidence){
    /* score = a->Score; */
    
    if(UTR){
      sprintf(tmpstr,";homology_score=%1.2f;rpj=%1.0f",score,((score/EvidenceFactor) - EvidenceEW));strcat(attribute,tmpstr);
      /* sprintf(tmpstr,";homology_score=%1.2f",score);strcat(attribute,tmpstr); */
    }
  }else{
    score = (d->Donor->Score + a->Acceptor->Score)/2;
  }
  if (!(strcmp(d->Donor->subtype,sU12gtag))||!(strcmp(d->Donor->subtype,sU12atac))){
    strcpy(intronType,"U12");
  }
  if (!(strcmp(d->Donor->subtype,sU12gtag))){
    strcpy(intronSubtype,"GT-AG");
  }
  if (!(strcmp(d->Donor->subtype,sU12atac))){
    strcpy(intronSubtype,"AT-AC");
  }
  if (!(strcmp(d->Donor->subtype,sU2gcag))){
    strcpy(intronSubtype,"GC-AG");
  }
  if (d->Strand == '-'){
    phase = (3 - a->Remainder)%3;
  }
  if (GFF3) {
    /* GFF3 format */
      if (! d->evidence && ! a->evidence){
	if(!strcmp(eType,sINTRON)||!strcmp(eType,sUTRINTRON)||!strcmp(eType,sUTR5INTRON)||!strcmp(eType,sUTR3INTRON)){
	  sprintf(tmpstr,";etype=%s",eType);strcat(attribute,tmpstr);
	}
	if (d->Strand == cFORWARD){
	  sprintf(tmpstr,";donor_score=%1.2f;acceptor_score=%1.2f;acceptor_profile_score=%1.2f",d->Donor->Score,a->Acceptor->Score,a->Acceptor->ScoreAccProfile);strcat(attribute,tmpstr);
	    
	  if (PPT){
	    sprintf(tmpstr,";ppt_score=%1.2f;ppt_pos=%i",a->Acceptor->ScorePPT,a->Acceptor->PositionPPT);strcat(attribute,tmpstr);
	    }
	  if ((BP && a->Acceptor->class == U2)||(a->Acceptor->class != U2)){
	    sprintf(tmpstr,";bp_score=%1.2f;bp_pos=%i",a->Acceptor->ScoreBP,a->Acceptor->PositionBP);strcat(attribute,tmpstr);
	  } 
	}else{
	  sprintf(tmpstr,";donor_score=%1.2f;acceptor_score=%1.2f;acceptor_profile_score=%1.2f",a->Acceptor->Score,d->Donor->Score,d->Donor->ScoreAccProfile);strcat(attribute,tmpstr);
	    
	  if (PPT){
	    sprintf(tmpstr,";ppt_score=%1.2f;ppt_pos=%i",d->Donor->ScorePPT,d->Donor->PositionPPT);strcat(attribute,tmpstr);
	    }
	  if ((BP && d->Donor->class == U2)||(d->Donor->class != U2)){
	    sprintf(tmpstr,";bp_score=%1.2f;bp_pos=%i",d->Donor->ScoreBP,d->Donor->PositionBP);strcat(attribute,tmpstr);
	  }
	}
      }
    
    printf ("%s\t%s%s%s\tintron\t%ld\t%ld\t%1.2f\t%c\t%hd\tID=intron_%s%s%s_%ld.%i;Parent=%s%s%s_%ld;type=%s;subtype=%s%s\n",
	    /* correct stop codon position, Terminal- & Terminal+ */ 
	    Name,
	    evidence? EVIDENCE : VERSION,
	    strlen(GenePrefix)>0?"-" : "",
	    GenePrefix,     
	    start,
	    end,
	    (score==MAXSCORE)? 0.0:score,
	    a->Strand,
	    phase,
	    GenePrefix,
	    strlen(GenePrefix)>0?"-" : "",
	    Name,
	    ngen,
	    numInt,
	    GenePrefix,
	    strlen(GenePrefix)>0?"-" : "",
	    Name,
	    ngen,
	    intronType,
	    intronSubtype,
	    attribute
	    );
  } else {
    if (GFF){		 
      /* GFF format */
      printf ("%s\t%s%s%s\t%s_intron\t%ld\t%ld\t%1.2f\t%c\t%hd\t%s%s%s_%ld\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
	      Name,
	      evidence? EVIDENCE : VERSION,
	      strlen(GenePrefix)>0?"-" : "",
	      GenePrefix,     
	      intronType,
	      start,
	      end,
	      (score==MAXSCORE)? 0.0:score,
	      a->Strand,
	      phase,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen);	  	
    }
  }

}
/* Print a predicted intron from an assembled gene: gff/geneid format */
void PrintGExon(  exonGFF *a,
		  int nSegments,
		  char Name[],
		  long ngen,
		  int nExon,
		  char* GenePrefix,
		  int evidence,
		  float score)
{
  exonGFF* d =a;
  exonGFF* e =a;
  char attribute[MAXSTRING] = "";
  char tmpstr[MAXSTRING] = "";
  float kb=1000.000;
  
  if (a->Donor->Position == a->Acceptor->Position - 1){return;}
  float homology_score = 0.0;
  float rpkm = 0.0;
  long start = 0;
  long end = 0;
  float partialScore = 0.0;
  if (nSegments == 1){
    homology_score = (a->HSPScore);
    score = (a->Score);
    partialScore = (a->PartialScore);
    start = (a->evidence)? a->Acceptor->Position: a->Acceptor->Position + a->offset1;
    end = (a->evidence)? a->Donor->Position: a->Donor->Position + a->offset2;
    d = a;
    rpkm = ((a->R)/((end - start + 1)/kb))/MRM; 
  }
  if (nSegments == 2){
    homology_score = (a->PreviousExon->HSPScore + a->HSPScore);
    score = (a->PreviousExon->Score + a->Score);
    partialScore = (a->PreviousExon->PartialScore + a->PartialScore);
    start = (a->PreviousExon->evidence)? a->PreviousExon->Acceptor->Position: a->PreviousExon->Acceptor->Position + a->PreviousExon->offset1;
    end = (a->evidence)? a->Donor->Position: a->Donor->Position + a->offset2;
    d = a->PreviousExon;
    rpkm = ((a->R + a->PreviousExon->R)/((end - start + 1)/kb))/MRM; 
  }
  if (nSegments == 3){
    homology_score = (a->PreviousExon->PreviousExon->HSPScore + a->PreviousExon->HSPScore + a->HSPScore);
    score = (a->PreviousExon->PreviousExon->Score + a->PreviousExon->Score + a->Score);
    partialScore = (a->PreviousExon->PreviousExon->PartialScore + a->PreviousExon->PartialScore + a->PartialScore);
    start = (a->PreviousExon->PreviousExon->evidence)? a->PreviousExon->PreviousExon->Acceptor->Position: a->PreviousExon->PreviousExon->Acceptor->Position + a->PreviousExon->PreviousExon->offset1;
    end = (a->evidence)? a->Donor->Position: a->Donor->Position + a->offset2;
    d = a->PreviousExon->PreviousExon;
    rpkm = ((a->R + a->PreviousExon->PreviousExon->R + a->PreviousExon->R)/((end - start + 1)/kb))/MRM; 
  }
    
  if (GFF3)
    {
      /* GFF3 format 5_prime_partial=true ???*/
      if (e->five_prime_partial) { strcpy(attribute,";5_prime_partial=true");}
      if (e->three_prime_partial) { strcat(attribute,";3_prime_partial=true");}
      if (! e->evidence){
	if (e->Strand == cFORWARD){
	  if (!strcmp(e->Type,sFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",a->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",d->Acceptor->Score,a->Donor->Score);strcat(attribute,tmpstr);
	    
	  }
	  if (!strcmp(e->Type,sTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",d->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sSINGLE)){
	    sprintf(tmpstr,";start_score=%1.2f",d->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",a->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",d->Acceptor->Score,a->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR5INTERNALHALF)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",d->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR3INTERNALHALF)){
	    sprintf(tmpstr,";donor_score=%1.2f",a->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",d->Acceptor->Score);strcat(attribute,tmpstr);
	  }

	}else{
	  if (!strcmp(e->Type,sFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",a->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",d->Donor->Score,a->Acceptor->Score);strcat(attribute,tmpstr); 
	  }
	  if (!strcmp(e->Type,sTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",d->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sSINGLE)){
	    sprintf(tmpstr,";start_score=%1.2f",d->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRFIRST)){
	    sprintf(tmpstr,";donor_score=%1.2f",a->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRINTERNAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f;donor_score=%1.2f",d->Donor->Score,a->Acceptor->Score);strcat(attribute,tmpstr); 
	  }
	  if (!strcmp(e->Type,sUTR5INTERNALHALF)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",d->Donor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTR3INTERNALHALF)){
	    sprintf(tmpstr,";donor_score=%1.2f",a->Acceptor->Score);strcat(attribute,tmpstr);
	  }
	  if (!strcmp(e->Type,sUTRTERMINAL)){
	    sprintf(tmpstr,";acceptor_score=%1.2f",d->Donor->Score);strcat(attribute,tmpstr);
	  }
	}	
	if (SRP){sprintf(tmpstr,";homology_score=%1.2f",homology_score);strcat(attribute,tmpstr);}
	if(UTR){
	  sprintf(tmpstr,";rpkm=%1.2f",rpkm);strcat(attribute,tmpstr);
	}
      }

      printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%s\tID=exon_%s%s%s_%ld.%i;Parent=mRNA_%s%s%s_%ld%s\n",
	      /* correct stop codon position, Terminal- & Terminal+ */ 
	      Name,
	      (e->evidence)? EVIDENCE : VERSION,
	      strlen(GenePrefix)>0?"-" : "",
	      GenePrefix,     
	      "exon",
	      start,
	      end,
	      (score==MAXSCORE)? 0.0:score,
	      e->Strand,
	      ".",
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen,
	      nExon,
	      GenePrefix,
	      strlen(GenePrefix)>0?"-" : "",
	      Name,
	      ngen,
	      attribute);
      
    }
  else
    {
      if (GFF){
	/* GFF format */
	printf ("%s\t%s%s%s\t%s\t%ld\t%ld\t%1.2f\t%c\t%s\t%s%s%s_%ld\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		Name,
		(e->evidence)? EVIDENCE : VERSION,
		strlen(GenePrefix)>0?"-" : "",
		GenePrefix,     
		"exon",
		start,
		end,
		(score==MAXSCORE)? 0.0:score,
		e->Strand,
		".",
		GenePrefix,
		strlen(GenePrefix)>0?"-" : "",
		Name,
		ngen);
      } else {
	/* Default format for genes */
	printf ("%8s %8ld %8ld\t%5.2f\t%c %s %s\t%5.2f\t%5.2f\t%5.2f\t%5.2f\n",
		/* correct stop codon position, Terminal- & Terminal+ */ 
		"exon",
		start,
		end,
		(score==MAXSCORE)? 0.0:score,
		e->Strand,
		".",
		".",
		d->Acceptor->Score,
		a->Donor->Score,
		partialScore,
		e->HSPScore);
      }
    }
}

/* Print a predicted exon from a assembled gene: XML format */
void PrintXMLExon(exonGFF *e,
                  char Name[],
                  long ngen,
                  long nExon,
                  int type1,
                  int type2,
		  char* GenePrefix) 
{
  char Type[MAXTYPE];
  
  /* XML format */
  /* exon*/
  printf("      <exon idExon=\"%s%s.G%ldE%ld\" type=\"%s\" frame=\"%hd\" score=\"%.2f\">\n",
		 GenePrefix,Name,ngen,nExon,e->Type,e->Frame,e->Score);
  
  /* Both sites */
  Type[0] = '\0';
  switch(type1)
    {
    case ACC: strcpy(Type,sACC); break;
    case STA: strcpy(Type,sSTA); break;
    case DON: strcpy(Type,sDON); break;
    case STO: strcpy(Type,sSTO); break;
    case POL: strcpy(Type,sPOL); break;
    case TSS: strcpy(Type,sTSS); break;
    case TES: strcpy(Type,sTES); break;
    }
  
  printf("         <site idSite=\"%s%s.G%ldE%ldS1\" type=\"%s\" position=\"%ld\" score=\"%.2f\" />\n",
		 GenePrefix,Name,ngen,nExon,Type,e->Acceptor->Position + e->offset1,e->Acceptor->Score);
  
  Type[0] = '\0';
  switch(type2)
    {
    case ACC: strcpy(Type,sACC); break;
    case STA:strcpy(Type,sSTA); break;
    case DON:strcpy(Type,sDON); break;
    case STO:strcpy(Type,sSTO); break;
    case POL: strcpy(Type,sPOL); break;
    case TSS: strcpy(Type,sTSS); break;
    case TES: strcpy(Type,sTES); break;
    }
  
  printf("         <site idSite=\"%s%s.G%ldE%ldS2\" type=\"%s\" position=\"%ld\" score=\"%.2f\" />\n",
		 GenePrefix,Name,ngen,nExon,Type,e->Donor->Position + e->offset2,e->Donor->Score);
  
  printf("      </exon>\n");
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>PrintSites.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Print lists of predicted signals (motif, score, position) using the selected
output format. There are some parts of the list which will be not output to
avoid printing twice the same signal (overlapping of fragments implies
repeated computing). Before printing, signal limits are modified to display
the positions of the core (AG, GT, ATG or TGA|TAG|TAA) as pos1 and pos2. Motifs
are always printed using the correct reading sense (+ or -) as positive.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void PrintSite(site* s, int type,
               char Name[], int Strand,
               char* seq, profile* p)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Processing information about a signal to print its motif but anchored at the
core (ATG, AG, GT or TGA|TAA|TAG) by computing the values k and offset (see
profiles), and taking into account the COFFSET: everything according to the
signal type and format (gff/geneid). Output motif, score and position of the
input site.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void PrintSites (site* s,
                 long ns,
                 int type,
                 char Name[],
                 int Strand,
                 long l1, long l2,
                 char* seq,
                 profile *p)

</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Print a list of sites, but only the signals between "i" and "printPoint" which
are values depending on the type of the signals. This is to avoid print the
same signal twice in two different fragments due to the overlapping.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: PrintSites                                                   *
*                                                                        *
*   Print predicted signals (motif, score and position)                  *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: PrintSites.c,v 1.15 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

extern int GFF;
extern int GFF3;
extern int BP;
extern int PPT;
extern int U12;

/* Print a individual signal according to the selected format */
void PrintSite(site* s, int type,
               char Name[], int Strand,
               char* seq, profile* p)
{
  int k;
  char Type[MAXTYPE];
  char strand;
  int offset;
  char sAux[MAXSTRING];
  char attribute[MAXSTRING] = "";
  char tmpstr[MAXSTRING] = "";
  int i;
  int acc_context;
  acc_context = 0;
  
  /* Corrections because of geneid works with coding (useful) positions */
  /* position + k means "real beginning of the signal" */
  /* position + offset means "real end of the signal" */
  Type[0] = '\0';
  switch(type)
    {
    case ACC: strcpy(Type,sACC);
      k = -1;
      offset = 1;
      break;
    case DON:strcpy(Type,sDON);
      k = 0;      
      offset = 1;
      break;
    case STO:strcpy(Type,sSTO);
      k = 1;
      offset = 2;
      break;
    case STA:strcpy(Type,sSTA);
      k = 0;
      offset = 2;
      break;
    case TSS: strcpy(Type,sTSS);
      k = 0;
      offset = 0;
      break;
    case TES: strcpy(Type,sTES);
      k = 0;
      offset = 0;
      break;
	default:
	  /* It will be supposed to be an acceptor splice site */
	  strcpy(Type,sACC);
      k = -1;
      offset = 1;
      break;
    }
  
  /* Depending on the strand: exchange k and offset */
  /* Incomplete signals are filled in with "*" */
  if(type == ACC){acc_context = ACCEPTOR_CONTEXT - p->offset + 3;} /*The 3 is to make sure the full length of the branch profile is included*/
  switch(Strand)
    {
    case FORWARD: strand = '+';
      for(i=0; i < p->dimension + acc_context; i++)
		if (s->Position - p->offset - acc_context + i >= 0)
		  sAux[i] = seq[s->Position - p->offset - acc_context + i];
		else
		  sAux[i] = '*';
      sAux[i] = '\0';
      break; 
    case REVERSE: strand = '-';
      k = -k;
      offset = -offset;
      ReverseSubSequence(s->Position - (p->dimension - p->offset - 1), 
						 s->Position + (p->offset + acc_context ), seq, sAux);    
      sAux[p->dimension + acc_context] = '\0'; 
      break;
	default: 
	  /* It will supposed to be forward */
	  strand = '+';
      for(i=0; i < p->dimension + acc_context; i++)
		if (s->Position - p->offset - acc_context - p->order + i >= 0)
		  sAux[i] = seq[s->Position - p->offset - acc_context + i];
		else
		  sAux[i] = '*';
      sAux[i] = '\0';
      break;
    }
  
  /* Effective output for this signal */
  if (GFF3)
    {
      if(type == ACC){
	sprintf(tmpstr,";acceptor_profile_score=%1.2f",s->ScoreAccProfile);strcat(attribute,tmpstr);
	    if (PPT){
	      sprintf(tmpstr,";ppt_score=%1.2f;ppt_pos=%i",s->ScorePPT,s->PositionPPT);strcat(attribute,tmpstr);
	    }
	    if ((BP && s->class == U2)||(s->class != U2)){
	      sprintf(tmpstr,";bp_score=%1.2f;bp_pos=%i",s->ScoreBP,s->PositionBP);strcat(attribute,tmpstr);
	    }
	}
	sprintf(tmpstr,";type=%s;subtype=%s",s->type,s->subtype);strcat(attribute,tmpstr);
      
      /* Print site: gff format */
      printf("%s\t%s\t%s\t%ld\t%ld\t%5.2f\t%c\t.\tseq=%s%s\n",
	     Name,
	     SITES,
	     Type,
	     (offset>0)? 
	     s->Position+k+COFFSET : 
	     s->Position+k+offset+COFFSET,
			 
	     (offset>0)? 
	     s->Position+k+offset+COFFSET : 
	     s->Position+k+COFFSET,
			 
	     s->Score,
	     strand,
	     sAux,
	     attribute);
    }
  else
    {
      if (GFF)
	{
	  /* Print site: gff format */
	  printf("%s\t%s\t%s:%s\t%ld\t%ld\t%5.2f\t%c\t.\t# %s\n",
		 Name,
		 SITES,
		 Type,
		 s->subtype,
		 (offset>0)? 
		 s->Position+k+COFFSET : 
		 s->Position+k+offset+COFFSET,
			 
		 (offset>0)? 
		 s->Position+k+offset+COFFSET : 
		 s->Position+k+COFFSET,
			 
		 s->Score,
		 strand,
		 sAux);
	}
      else
	{
	  if (type != ACC)
	    /* Print site: default format */
	    printf("%8s %8ld %8ld\t%5.2f\t%c\t%s\t%s\n",
		   Type,
		   (offset>0)? 
		   s->Position+k+COFFSET : 
		   s->Position+k+offset+COFFSET,
			   
		   (offset>0)? 
		   s->Position+k+offset+COFFSET : 
		   s->Position+k+COFFSET,
			   
		   s->Score,
		   strand,
		   sAux,
		   s->subtype);
			   
	  else
	    /* Print site: default format */
	    printf("%8s %8ld %8ld\t%5.2f\t%5.2f\t%5.2f\t%3d\t%5.2f\t%3d\t%c\t%s\t%s\n",
		   Type,
		   (offset>0)? 
		   s->Position+k+COFFSET : 
		   s->Position+k+offset+COFFSET,
			   
		   (offset>0)? 
		   s->Position+k+offset+COFFSET : 
		   s->Position+k+COFFSET,
			   
		   s->Score,
		   s->ScoreAccProfile,
		   s->ScorePPT,
		   s->PositionPPT,
		   s->ScoreBP,
		   s->PositionBP,
		   strand,
		   sAux,
		   s->subtype);
	}
    }
}

/* Print a list of signals according to the selected format */
void PrintSites (site* s,
                 long ns,
                 int type,
                 char Name[],
                 int Strand,
                 long l1, long l2,
                 long lowerlimit,
                 char* seq,
                 profile *p)
{
  long i;
  char Type[MAXTYPE];
  char strand;
  long limit;
  long printPoint;
  
  /* Skip repeated sites because of overlapping fragments */
  /* depending on the type of the output signals */
  limit = l1 + OVERLAP;
  i = 0;
  printPoint = ns;
  Type[0] = '\0';
  switch(type)
    {
    case ACC: strcpy(Type,sACC);
      if ((Strand == REVERSE) && (l1 != lowerlimit))
		{
		  i = ns-1;
		  while(i>=0 && ((s+i)->Position < limit))
			i--;
		  printPoint = i+1;
		  i = 0;
		}
      break;
	  
    case STA:strcpy(Type,sSTA);
      if ((Strand == REVERSE) && (l1 != lowerlimit))
		{
		  i = ns-1;
		  while(i>=0 && ((s+i)->Position < limit))
			i--;
		  printPoint = i+1;
		  i = 0;
		}
      break;
	  
    case DON:strcpy(Type,sDON);
      if ((Strand == FORWARD) && (l1 != lowerlimit))
		{
		  i = 0;
		  while(i<ns && ((s+i)->Position < limit))
			i++;
		}
      break;
      
    case STO:strcpy(Type,sSTO);
      if ((Strand == FORWARD) && (l1 != lowerlimit))
		{
		  i = 0;
		  while(i<ns && ((s+i)->Position < limit))
			i++;
		}
      if ((Strand == REVERSE) && (l1 != lowerlimit))
		{
		  i = ns-1;
		  while(i>=0 && ((s+i)->Position < limit))
			i--;
		  printPoint = i+1;
		  i = 0;
		}
      break;

    case TSS:strcpy(Type,sTSS);
      if ((Strand == FORWARD) && (l1 != lowerlimit))
		{
		  i = 0;
		  while(i<ns && ((s+i)->Position < limit))
			i++;
		}
      break;

    case TES:strcpy(Type,sTES);
      if ((Strand == FORWARD) && (l1 != lowerlimit))
		{
		  i = 0;
		  while(i<ns && ((s+i)->Position < limit))
			i++;
		}
      break;
    }
  
  strand = (Strand == FORWARD)? '+' : '-';
  
  /* Output header for the input (list, fragment) */
  printf("# %ss(%c) predicted in sequence %s: [%ld,%ld]\n",
		 Type,
		 strand,
		 Name, l1, l2);
  
  /* Print part of the list by computing the values i and printPoint */
  for (; i < printPoint; i++)
    PrintSite((s+i),type,Name,Strand,seq,p);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>readargv.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Read the command line options selected by the user, checking incompatibilities
among options or problems with the number of input filenames. Every chosen
option is represented by raising the corresponding flag (global var).
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void printHelp()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Output the list of available options.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void printDTD()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Output the Document Type Definition to validate the XML output (only for best
predicted genes).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void readargv (int argc,char* argv[],
               char* ParamFile, char* SequenceFile,
               char* ExonsFile, char* HSPFile) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Read the options selected by the user watching incompatibilities (among
different options and about number of input filenames), setting the proper
global vars (geneid.c) and acquiring the name of different external
but optional filenames: parameter, exons (evidences) and similarity to
protein regions.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: readargv                                                     *
*                                                                        *
*   Read set up options and filenames from user input                    *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: readargv.c,v 1.23 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* geneid.c external vars */
extern int  SFP,SDP,SAP,STP,
            EFP,EIP,ETP,EXP,ESP,EOP,
            U12, PRINTINT,RSS,
            VRB,
            FWD,RVS,
            GENEID, GENAMIC,
            GFF, GFF3, X10,
            EVD, SRP, BEG, UTR,
            scanORF, XML, cDNA, PSEQ, tDNA,
            SGE;
extern float EW,EvidenceEW,MRM;
extern long LOW,HI;

/* required by getopts */
extern char* optarg;
extern int optind;

char* USAGE="NAME\n\tgeneid - a program to annotate genomic sequences\nSYNOPSIS\n\tgeneid\t[-bdaefitnxszru]\n\t\t[-TDAZU]\n\t\t[-p gene_prefix]\n\t\t[-G] [-3] [-X] [-M] [-m]\n\t\t[-WCF] [-o]\n\t\t[-j lower_bound_coord]\n\t\t[-k upper_bound_coord]\n\t\t[-N numer_nt_mapped]\n\t\t[-O <gff_exons_file>]\n\t\t[-R <gff_annotation-file>]\n\t\t[-S <gff_homology_file>]\n\t\t[-P <parameter_file>]\n\t\t[-E exonweight]\n\t\t[-V evidence_exonweight]\n\t\t[-Bv] [-h]\n\t\t<locus_seq_in_fasta_format>\nRELEASE\n\tgeneid v 1.4\n";

void printHelp()
{
  printf(USAGE);

  printf ("OPTIONS\n");
  
  printf("\t-b: Output Start codons\n");
  printf("\t-d: Output Donor splice sites\n");
  printf("\t-a: Output Acceptor splice sites\n");
  printf("\t-e: Output Stop codons\n");
  
  printf("\t-f: Output Initial exons\n");
  printf("\t-i: Output Internal exons\n");
  printf("\t-t: Output Terminal exons\n");
  printf("\t-n: Output introns\n");
  printf("\t-s: Output Single genes\n");
  printf("\t-x: Output all predicted exons\n");
  printf("\t-z: Output Open Reading Frames\n\n");
  
  printf("\t-T: Output genomic sequence of exons in predicted genes\n");
  printf("\t-D: Output genomic sequence of CDS in predicted genes\n");
  printf("\t-A: Output amino acid sequence derived from predicted CDS\n\n");
  printf("\t-p: Prefix this value to the names of predicted genes, peptides and CDS\n\n");

  printf("\t-G: Use GFF format to print predictions\n");
  printf("\t-3: Use GFF3 format to print predictions\n");
  printf("\t-X: Use extended-format to print gene predictions\n");
  printf("\t-M: Use XML format to print gene predictions\n");
  printf("\t-m: Show DTD for XML-format output \n\n");

  printf("\t-j  <coord>: Begin prediction at this coordinate\n");
  printf("\t-k  <coord>: End prediction at this coordinate\n");  
  printf("\t-N  <num_reads>: Millions of reads mapped to genome\n");  
  printf("\t-W: Only Forward sense prediction (Watson)\n");
  printf("\t-C: Only Reverse sense prediction (Crick)\n");
  printf("\t-U: Allow U12 introns (Requires appropriate U12 parameters to be set in the parameter file)\n");
  printf("\t-r: Use recursive splicing\n");
  printf("\t-F: Force the prediction of one gene structure\n");
  printf("\t-o: Only running exon prediction (disable gene prediction)\n");
  printf("\t-O  <exons_filename>: Only running gene prediction (not exon prediction)\n");
  printf("\t-Z: Activate Open Reading Frames searching\n\n");
  
  printf("\t-R  <exons_filename>: Provide annotations to improve predictions\n");
  printf("\t-S  <HSP_filename>: Using information from protein sequence alignments to improve predictions\n\n");
  printf("\t-u: Turn on UTR prediction. Only valid with -S option: HSP/EST/short read ends are used to determine UTR ends\n");
  
  printf("\t-E: Add this value to the exon weight parameter (see parameter file)\n");
  printf("\t-V: Add this value to the score of evidence exons \n");
  printf("\t-P  <parameter_file>: Use other than default parameter file (human)\n\n");
  
  printf("\t-B: Display memory required to execute geneid given a sequence\n");
  printf("\t-v: Verbose. Display info messages\n");
  printf("\t-h: Show this help\n");

  printf ("AUTHORS\n");
  printf("\t%s has been developed by Enrique Blanco, Tyler Alioto and Roderic Guigo.\n\tParameter files have been created by Genis Parra and Tyler Alioto. Any bug or suggestion\n\tcan be reported to geneid@crg.es\n",VERSION);

  printf("\n\n\n");
}

void printDTD()
{
  printf("<?xml version=\"1.0\" ?>");
  printf("<!-- DTD for XML format in geneid output -->");

   printf("<!-- Element declarations -->");
   printf("<!ELEMENT prediction (gene*)>");
   printf("<!ELEMENT gene ((exon+),cDNA,protein)>");
   printf("<!ELEMENT exon (site,site)>");
   printf("<!ELEMENT cDNA (#PCDATA)>");
   printf("<!ELEMENT protein (#PCDATA)>");

   printf("<!-- Attribute declarations -->");
   printf("<!ATTLIST prediction");
        printf("\tlocus    CDATA   #REQUIRED");
        printf("\tlength   CDATA   #IMPLIED");
        printf("\tsource   CDATA   #IMPLIED");
        printf("\tdate     CDATA   #IMPLIED");
        printf("\tgenes    CDATA   #REQUIRED");
	    printf("\tscore    CDATA   #REQUIRED>");

   printf("<!ATTLIST gene");
        printf("\tidGene   ID      #REQUIRED");
        printf("\tstrand   (fwd|rvs)   #IMPLIED");
        printf("\tnExons   CDATA   #IMPLIED");
        printf("\tscore    CDATA   #REQUIRED>");

   printf("<!ATTLIST exon");  
        printf("\tidExon   ID      #REQUIRED");
        printf("\ttype     (First | Internal | Terminal | Single) #REQUIRED");
	printf("frame    (0|1|2) #REQUIRED");
        printf("\tscore    CDATA   #REQUIRED>");

   printf("<!ATTLIST site");
        printf("\tidSite   ID      #REQUIRED");
        printf("\ttype     (Acceptor | Donor | Start | Stop) #REQUIRED");
	printf("position CDATA   #REQUIRED");
        printf("\tscore    CDATA   #REQUIRED>\n\n");
}

void readargv (int argc,char* argv[],
			   char* ParamFile, char* SequenceFile,
	       char* ExonsFile, char* HSPFile, char* GenePrefix) 
{
  int c;
  int error=0;
  int geneidOpts = 0;
  int genamicOpts = 0;
  int printOptions =0;
  int NOpt =0;
  char mess[MAXSTRING];
  char *dummy1;
  char *dummy2;
  char *dummy3;
  /* Reading setup options */
  while ((c = getopt(argc,argv,"oO:bdaefitnsrxj:k:N:p:UDATzZXmMG3BvE:V:R:S:WCFP:hu")) != -1)
    switch(c)
      {
      case 'B': BEG++; 
		break;
	  case 'C': FWD--;
		/* geneidOpts++; */
		break;
	  case 'T': tDNA++;
		genamicOpts++;
		break;
	  case 'D': cDNA++;
		genamicOpts++;
		break;
	  case 'A': PSEQ++;
		genamicOpts++;
		break;
	  case 'p': strcpy (GenePrefix,optarg);
		genamicOpts++;
		break;
	  case 'E': EW = atof(optarg);
		geneidOpts++;
		break;
	  case 'V': EvidenceEW = atof(optarg);
		genamicOpts++;
		break;
	  case 'F': SGE++;
		geneidOpts++;
		break;
	  case 'G': GFF++;
		break;
	  case '3': GFF3++;
	  	GFF++;
		break;
	  case 'M': XML++;
	        genamicOpts++;
		break;
	  case 'O': GENEID--;
		strcpy (ExonsFile,optarg);
		break;
	  case 'P': strcpy (ParamFile,optarg); 
		break;
          case 'R': EVD++;
		strcpy (ExonsFile,optarg);
		geneidOpts++;
		break;
          case 'S': SRP++;
		strcpy (HSPFile,optarg);
		geneidOpts++;
		break;
          case 'u': UTR++;
		geneidOpts++;
		break;
	  case 'W': RVS--;
		/* geneidOpts++; */
		break; 
          case 'X': X10++;
		genamicOpts++;
		break;
          case 'Z': scanORF++;
		geneidOpts++;
		break;      
	  case 'a': SAP++;
		geneidOpts++;
		printOptions++;
		break;
          case 'b': SFP++;
		geneidOpts++;
		printOptions++;
		break;
      case 'd': SDP++;
		geneidOpts++;
		printOptions++;
		break;
	  case 'e': STP++;
		geneidOpts++;
		printOptions++;
		break;
      case 'f': EFP++;
		geneidOpts++;
		printOptions++;
		break;
	  case 'h': printHelp();
		exit(0);
		break;
      case 'i': EIP++;
		geneidOpts++;
		printOptions++;
		break;
	  case 'j': LOW = strtol(optarg,&dummy1,0);
		/* geneidOpts++; */
		break;
	  case 'k': HI = strtol(optarg,&dummy2,0);
		/* geneidOpts++; */
		break;
	  case 'N': MRM = strtof(optarg,&dummy3);
		geneidOpts++;
		NOpt++;
		break;
	  case 'U': U12++;
		geneidOpts++;
		break;
	  case 'r': RSS++;
		geneidOpts++;
		break;
	  case 'm': printDTD();
		exit(0);
		break;
	  case 'o': GENAMIC--;
		break;
      case 's': ESP++;
		geneidOpts++;
		printOptions++;
		break;
	  case 't': ETP++;
		printOptions++;
		geneidOpts++;
		break;
	  case 'n': PRINTINT++;
		printOptions++;
		/* geneidOpts++; */
		break;
      case 'v': VRB++;
		break;
	  case 'x': EXP++;
		geneidOpts++;
		printOptions++;
		break;
      case 'z': EOP++;
		geneidOpts++;
		printOptions++;
		break;
      }
  
  /* Setup Errors (a): Incompatible options selected */
  if (!GENEID && geneidOpts)
    printError("Incompatible options (with -O)");
  
  if (!GENAMIC && genamicOpts)
    printError("Incompatible options (with -o)");
  
  if (!GENAMIC && !GENEID)
    printError("Incompatible options (-o | -O)");
 
  if (XML && printOptions)
    printError("Incompatible options (-M | print gene features)"); 

  if (XML && (GFF || X10))
    printError("Incompatible options (XML and other output formats)");

  if (cDNA && GFF && !GFF3)
    printError("Incompatible options( -D | -G)");
  
  if (PSEQ && GFF && !GFF3)
    printError("Incompatible options( -A | -G)");

  if (UTR && !SRP)
    printError("UTR option ( -u )selected without required SR file ( -S <HSP_filename>)");
  if (NOpt && !UTR)
    printError("N option requires UTR option ( -u )");
  if (error)
	{
	  sprintf(mess,"Wrong usage of options\n%s",USAGE);
	  printError(mess);
	}

  /* Setup Errors (b): Wrong number of filenames */
  /* Read the name of the input fasta file */
  if (optind < argc)
    {
      strcpy(SequenceFile,argv[optind]);
      optind++;
      if (optind < argc)
		{ 
          sprintf(mess,"Input contains more than one file but only one is required\n%s",USAGE);
		  printError(mess);
		}
    }
  else
    if (GENEID)
      {
        sprintf(mess,"One filename is required (DNA sequence, Fasta format)\n%s",USAGE);
		printError(mess);
      }
  
  /* Default parameter file selected if option -P not used */
  if (!strcmp(ParamFile,""))
    strcpy(ParamFile,PARAMETERFILE);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>ReadExonsGFF.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Read an external file of exons. These annotations will be added in the
final gene prediction either forcing to include them or mixing with the
ab initio predictions (depending on the existence of value in the group
field (gff) of annotations to preserve or not the complete annotated gene).
<br><p>
<tt>GFF</tt> format line (<i>tab</i> as field separator):
</p><ul>
<li>Name: locusname of the input sequence.
</li><li>Source: program used to produce the output.
</li><li>Type: biological feature described here.
</li><li>Begin: left position in the sequence.
</li><li>End right position in the sequence.
</li><li><font color="red">Score</font>: probability to be a real prediction.
</li><li>Strand: forward or reverse reading sense.
</li><li><font color="red">Frame</font>: number of nucleotides of the left non complete codon.
</li><li><font color="red">[group]</font>: The way to group a set of exons forming a gene. 
</li></ul>
<font color="green">
<tt>geneid</tt> wildcards: represented with a dot '<font size="+2" color="green">.</font>'
<ul>
<li>Score: maximum score will be assigned to the annotation.
</li><li>Frame: three exons will be created from this one (3 reading frames).
</li><li>Group: If is present, the set of annotations (exons) with the same group
will be preserved as a complete gene as long as they match the gene assembling
rules. If not, annotations will be mixed with ab initio predictions as long
as they might contribute to be part of the best genes.
</li></ul>
</font>
<center><font color="red">-- Annotations MUST be ordered by left position (beginning) --</font></center>
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long ReadExonsGFF (char *FileName,
                   packEvidence* pv,
                   dict* d)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Input exons from an external file. They must be sorted by the left position
(increasing order). It returns the number of created annotations. Exons
with unknown (not in gene model) features are skipped, displaying one warning
for every one.
</font>
</div>
</td>
</tr><tr>
<td><font size="2" face="courier" color="red">
<pre>packEvidence* SelectEvidence(packExternalInformation* external, 
                             char* Locus)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Select the group of annotations to be integrated into the predictions according 
to current Locus name (using a hash table - dictionary of locus). 
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: ReadExonsGFF                                                 *
*                                                                        *
*   Reading exons (GFF format) from file                                 *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: ReadExonsGFF.c,v 1.14 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"
extern float EvidenceEW;
extern float EvidenceFactor;
extern int FWD;
extern int RVS;
extern long LOW;
extern long HI;

/* According to Locusname, select a group of annotations */
packEvidence* SelectEvidence(packExternalInformation* external, 
			     char* Locus)
{
  int a;
  packEvidence* p;
  
  /* 1. Select the position in the array corresponding to Locus */
  a = getkeyDict(external->locusNames, Locus);
  if (a == NOTFOUND)
    p = NULL;
  else
    {
      p = external->evidence[a];

      /* 2. Init counters */
      external->i1vExons = 0;
      external->i2vExons = 0;
      external->ivExons = 0;
    }
  
  return(p);
}

/* Read annotations (exons) to improve or fixed some gene prediction */
/* GFF format: tab "\t" is the field separator and # for comments */
/* Name  Source  Type  Begin  End  Score  Strand  Frame  [group] */
long ReadExonsGFF (char *FileName, 
		   packExternalInformation* external, 
		   dict* d)
{
  /* File handle */
  FILE *file;
  
  /* Final number of exons loaded from file (including copies) */
  long i,j;
  
  /* Split every input line into several tokens (gff records) */
  char line[MAXLINE];
  char lineCopy[MAXLINE];
  char *line1;
  char *line2;
  char *line3;
  char *line4;
  char *line5;
  char *line6;
  char *line7;
  char *line8;
  char *line9;
  
  /* Control of good sorting property: starting position, increasing */
  long lastAcceptor[MAXNSEQUENCES];
  long currAcceptor;

  /* If frame = '.' then make three copies of current exon (3 frames) */
  int three;

  /* Identifier for a sequence (from dictionary) */
  int a;

  char Locusname[LOCUSLENGTH];
  char saux[MAXTYPE];
  char c;
  int slen;
  char mess[MAXSTRING];
  
  int acceptorclass = U2;
  int donorclass = U2;
  char groupCopy[MAXLINE];
  char *k;
  char *v;

  char *utrintrontypes[] = {sUTR5INTRON,sUTR3INTRON};
  int introncopy;
  int isIntron = 0;
  exonGFF *original;
  /* 0. Open exons file to read the information */
  if ((file=fopen(FileName, "r"))==NULL)
    printError("The exonsGFF file can not be opened to read");
  
  /* 1. Reset counters */
  i = 0;
  three = 0; 
  for(i=0; i<MAXNSEQUENCES; i++) 
    lastAcceptor[i] = -INFI;
  
  /* 2. Read while there are exons left in the input file */
  while(fgets(line,MAXLINE,file)!=NULL)
    {
      /* 2.a. Comment or empty line: forget it */
      if (line[0]=='#' || line[0]=='\n')
	printMess("Skipping comment line in evidences file");
      else
	{
	  /* 2.b. Processing exon (annotation) */
	  /* Backup copy of the line to show error messages */
	  strcpy(lineCopy,line);
	  
	  /* Extracting GFF features */
	  line1 = (char *) strtok(line,"\t");
	  line2 = (char *) strtok(NULL,"\t");
	  line3 = (char *) strtok(NULL,"\t"); 
	  line4 = (char *) strtok(NULL,"\t");
	  line5 = (char *) strtok(NULL,"\t");
	  line6 = (char *) strtok(NULL,"\t");
	  line7 = (char *) strtok(NULL,"\t");
	  line8 = (char *) strtok(NULL,"\t");
	  line9 = (char *) strtok(NULL,"\n");
	  
	  /* There are 8 mandatory columns and the last one is optional */
	  if (line1 == NULL || line2 == NULL || line3 == NULL ||
	      line4 == NULL || line5 == NULL || line6 == NULL ||
	      line7 == NULL || line8 == NULL)
	    {
	      sprintf(mess,"Wrong GFF format in annotations (number of records):\n-->%s\n",lineCopy);
	      printError(mess);
	    }
	  
	  /* 1. Locusname: leave the exon into the correct array */
	  if (sscanf(line1,"%s",Locusname) != 1)
	    {
	      sprintf(mess,"Wrong GFF format in annotations (locusname):\n-->%s\n",lineCopy);
	      printError(mess);
	    }
	  
	  /* 2. Look-up the ID for that sequence */
	  a = setkeyDict(external->locusNames,Locusname);
	  if (a >= MAXNSEQUENCES)
	    printError("Too many DNA sequences: increase MAXNSEQUENCES parameter");

	  /* 3. Exon feature: Single, First, Internal, Terminal, ... */
	  if (sscanf(line3,"%s",
		     (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type) != 1)
	    {
	      sprintf(mess,"Wrong GFF format in annotations (feature):\n-->%s\n",lineCopy);
	      printError(mess);
	    }
	  
	  /* 4. Starting position */
	  if (sscanf(line4,"%ld",
		     &((external->evidence[a]->vSites + external->evidence[a]->nvSites)->Position)) != 1)
	    {
	      sprintf(mess,"Wrong GFF format in annotations (starting position):\n-->%s\n",lineCopy);
	      printError(mess);
	    }
	  
	  /* 5. Finishing position */
	  if (sscanf(line5,"%ld",
		     &((external->evidence[a]->vSites + external->evidence[a]->nvSites + 1)->Position)) != 1)
	    {
	      sprintf(mess,"Wrong GFF format in annotations (finishing position):\n-->%s\n",lineCopy);
	      printError(mess);
	    }
	  
	  /* 6. Score = float value or '.'(infinitum) */
	  if (sscanf(line6,"%f",&((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Score)) != 1)
	    {
	      if ((sscanf(line6,"%c",&c) != 1) || (c != '.'))
		{
		  sprintf(mess,"Wrong GFF format in annotations (score):\n-->%s\n",lineCopy);
		  printError(mess);
		}
	      (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Score = MAXSCORE;
	    }else{
	    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Score = ((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Score * EvidenceFactor) + EvidenceEW;
	  }
	  
	  /* 7. Strand (reading sense) [+|-] */
	  if ((sscanf(line7,"%c",
		      &((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand))!= 1) 
	      ||
	      (((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand != '+') 
	       && 
	       ((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand != '-')))
	    {       
	      sprintf(mess,"Wrong GFF format in annotations (strand):\n-->%s\n",lineCopy);
	      printError(mess);
	    }
	  if (((((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand == '-')&& RVS)||
	      (((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand == '+')&& FWD))
	    &&(
	       (LOW?((external->evidence[a]->vSites + external->evidence[a]->nvSites)->Position + 1 >= LOW):1)&&
	       (HI?((external->evidence[a]->vSites + external->evidence[a]->nvSites + 1)->Position < HI):1)
	      )){
	    /* 8. Frame = integer or '.' */
	    if (sscanf(line8,"%hd",
		       &((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame)) != 1)
	      {
		/* Is it a dot? */
		if ((sscanf(line8,"%c",&c)!= 1) || (c!='.'))
		  {
		    sprintf(mess,"Wrong GFF format in annotations (frame):\n-->%s\n",lineCopy);
		    printError(mess);
		  }
		/* make three copies */
		three = 1;
	      }
	    else
	      {
		/* Checking input frame between 0..2 */
		if (((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame < 0) 
		    || 
		    ((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame > 2))
		  {
		    sprintf(mess,"Wrong GFF value in annotations (frame not between 0..2):\n-->%s\n",lineCopy);
		    printError(mess);
		  }
	      }
	  
	    /* 9. Group: optional, string */
	    if (line9 != NULL)
	      {
		if (sscanf(line9,"%s",
			   (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group) != 1)
		  {
		    sprintf(mess,"Wrong GFF value in annotations (group):\n-->%s\n",lineCopy);
		    printError(mess);
		  }
		if (!(strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group,"."))){
		  /* strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group, ""); */
		  strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group, NOGROUP);
		}else{
		  /* Handle GFF3 format here*/
		  /* Parse group field into tokens delimited by '=;' */
		  /* copy the field first so as not to screw it up */
		  strcpy(groupCopy,line9);
		  k = (char *) strtok(groupCopy,"=");
		  if(k != NULL){strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group, NOGROUP);}
		    while (k != NULL)
		    {
		    
		      v = (char *) strtok(NULL,";\n");
/* 		      sprintf(mess,"Tags\n%s-->%s\n",k,v); */
/* 		      printMess(mess); */
		      if (!(strcmp(k,"Parent"))){
			if (!(strcmp(v,".")) || v == NULL){
			  strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group, NOGROUP);
			}else{
			  strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group, v);
			}
		      }
		      if(
			  (
			   (
			    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand == '+') 
			   && strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type,sINTRON)
			   && strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type,sUTRINTRON)
			   )
			  ||
			  (
			   (
			    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand == '-') 
			   && (!strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type,sINTRON)
			       || !strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type,sUTRINTRON)
			       )
			   )
			 ){
			if (!(strcmp(k,"donor"))){
			  if (!(strcmp(v,sU2))){
			    donorclass = U2;
			  }
			  if (!(strcmp(v,sU12gtag))){
			    donorclass = U12gtag;
			  }
			  if (!(strcmp(v,sU12atac))){
			    donorclass = U12atac;
			  }
			}
			if (!(strcmp(k,"acceptor"))){
			  if (!(strcmp(v,sU2))){
			    acceptorclass = U2;
			  }
			  if (!(strcmp(v,sU12gtag))){
			    acceptorclass = U12gtag;
			  }
			  if (!(strcmp(v,sU12atac))){
			    acceptorclass = U12atac;
			  }

			}
		      }else{
			if (!(strcmp(k,"acceptor"))){
			  if (!(strcmp(v,sU2))){
			    donorclass = U2;
			  }
			  if (!(strcmp(v,sU12gtag))){
			    donorclass = U12gtag;
			  }
			  if (!(strcmp(v,sU12atac))){
			    donorclass = U12atac;
			  }
			}
			if (!(strcmp(k,"donor"))){
			  if (!(strcmp(v,sU2))){
			    acceptorclass = U2;
			  }
			  if (!(strcmp(v,sU12gtag))){
			    acceptorclass = U12gtag;
			  }
			  if (!(strcmp(v,sU12atac))){
			    acceptorclass = U12atac;
			  }

			}
		      }
/* 		      sprintf(mess,"Tags\n%s-->%s\n",k,v); */
/* 		      printMess(mess); */
		      
		      k = strtok (NULL, "=");

		    }
/* 		  sprintf(mess,"donorclass=%i\tacceptorclass=%i\n",donorclass,acceptorclass); */
/* 		      printMess(mess); */
		      
		

		  /* if only one token, then leave it -- it's the group in GFF1 format */
		  /* process them in pairs, looking for 'Parent', 'donor', 'acceptor' */
		  /* valid values for donor and acceptor are 'U2', 'U12gtag', and 'U12atac' */
		  /* later we can add tags for stop codon values to ensure non-creation of stops across splice junctions */
		}
	      }
	    else
	      {
		/* This exon will be allowed to join to ab initio predictions */
		strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group, NOGROUP);
	      }
	  
	    /* 2.c. Process current exon */
	    /* (A). Checking exon feature (gene model): type.strand */
	    saux[0]='\0';
	    strcpy (saux, (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type);
	    slen = strlen(saux);
	    saux[slen++] = (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand;
	    saux[slen] = '\0';
	  
	    if (getkeyDict(d,saux) == NOTFOUND)
	      {
		/* Forget it: exon type is not in current gene model */
		sprintf(mess,"Wrong GFF feature in annotations (unknown):\n-->%s\n",lineCopy);
		printMess(mess); 
	      }
	    else
	      {
		/* (B). Well-sorted (by start position) list of read exons */
		currAcceptor = (external->evidence[a]->vSites + external->evidence[a]->nvSites)->Position;
		if (lastAcceptor[a] > currAcceptor)
		  {
		    sprintf(mess,"Order violation: annotations (starting position %ld):\n-->%s\n",
			    lastAcceptor[a],
			    lineCopy);  
		    printError(mess);  
		  }

		else
		  {
		    lastAcceptor[a] = currAcceptor;
		    if (!strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type,sINTRON)){
		      isIntron = 1;
		    }else{
		      isIntron = 0;
		    }
		    original = external->evidence[a]->vExons + external->evidence[a]->nvExons;
		    /* (C). Setting evidence splice sites to U2 class */
		    (external->evidence[a]->vSites + external->evidence[a]->nvSites)->class = acceptorclass;
		    (external->evidence[a]->vSites + external->evidence[a]->nvSites + 1)->class = donorclass;
/* 		    sprintf(mess,"donorclass=%i\tacceptorclass=%i\n",(external->evidence[a]->vSites + external->evidence[a]->nvSites + 1)->class,(external->evidence[a]->vSites + external->evidence[a]->nvSites)->class); */
/* 		      printMess(mess); */
		    /* (C). Setting dummy sites to this exon */
		    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Acceptor 
		      = (external->evidence[a]->vSites + external->evidence[a]->nvSites);
		    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Donor 
		      = (external->evidence[a]->vSites + external->evidence[a]->nvSites + 1);
			  
		    /* Updating information about sites to the range 0..L-1 */
		    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->offset1 = -COFFSET;
		    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->offset2 = -COFFSET;
			  
		    /* (D). Making three (two more) copies if needed */
		    if (three)
		      {
			/* Creating three exons (3 frames): sharing sites */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Acceptor = 
			  (external->evidence[a]->vSites + external->evidence[a]->nvSites);
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Donor = 
			  (external->evidence[a]->vSites + external->evidence[a]->nvSites + 1); 
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Acceptor = 
			  (external->evidence[a]->vSites + external->evidence[a]->nvSites);
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Donor = 
			  (external->evidence[a]->vSites + external->evidence[a]->nvSites + 1);
				  
			/* Updating information about sites to the range 0..L-1 */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->offset1 = -COFFSET;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->offset2 = -COFFSET;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->offset1 = -COFFSET;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->offset2 = -COFFSET;
				  
			/* Setting frame values */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame = 0;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Frame = 1;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Frame = 2;
				  
			/* Copy some exon attributes */
			strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Type,
			       (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type);
			strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Type,
			       (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type);
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Score = original->Score;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Score = original->Score;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Strand = original->Strand;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Strand = original->Strand;
		      
			/* Computing remainder from frame value for copies 1,2 */
			if (!strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Type,sINTRON)){
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Remainder = (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Frame;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Frame = 
			    (3 - (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Remainder)%3;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Remainder = (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Frame;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Frame = 
			    (3 - (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Remainder)%3;
			}else{
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Remainder = 
			    ((3 - (((external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Donor->Position - 
				    (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Acceptor->Position - 
				    (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Frame + 1)%3)) %3);
				  
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Remainder = 
			    ((3 - (((external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Donor->Position - 
				    (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Acceptor->Position - 
				    (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Frame + 1)%3)) %3);
			}
			/* The same group */
			strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Group,
			       original->Group);
			strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Group,
			       original->Group);
				  
			/* Evidence flag activated */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->evidence = 1;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->evidence = 1;
				  
		      } /* End of if(three) */   
		    /* (E). Doing the same for the original exon: */

		    /* Computing remainder from frame value */
		    if (!strcmp((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type,sINTRON)){
		      (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Remainder = (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame;
		      (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame = 
			(3 - (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Remainder)%3;
		    }else{
		    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Remainder = 
		      ((3 - (((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Donor->Position - 
			      (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Acceptor->Position - 
			      (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame + 1)%3)) %3);
		    }
		    /* Evidence flag activated */
		    (external->evidence[a]->vExons + external->evidence[a]->nvExons)->evidence = 1;
			  
		    /* Updating and checking loop counters */
		    external->evidence[a]->nvExons = (three)? 
		      external->evidence[a]->nvExons+3 : 
		      external->evidence[a]->nvExons+1;
		    
		    /* (D). Making necessary intron types */
		    if (isIntron)
		      {
			/* printMess("Making UTR3 and UTR5 Introns"); */
			for(introncopy = 0;introncopy<2;introncopy++){
			if (three){
			  /* Creating three exons (3 frames): sharing sites */
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Acceptor = 
			    (external->evidence[a]->vSites + external->evidence[a]->nvSites);
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Donor = 
			    (external->evidence[a]->vSites + external->evidence[a]->nvSites + 1); 
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Acceptor = 
			    (external->evidence[a]->vSites + external->evidence[a]->nvSites);
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Donor = 
			    (external->evidence[a]->vSites + external->evidence[a]->nvSites + 1);
				  
			  /* Updating information about sites to the range 0..L-1 */
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->offset1 = -COFFSET;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->offset2 = -COFFSET;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->offset1 = -COFFSET;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->offset2 = -COFFSET;
				  
			  /* Setting frame values */
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame = 0;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Frame = 1;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Frame = 2;
				  
			  /* Copy some exon attributes */
			  strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Type,utrintrontypes[introncopy]);
			  strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Type,utrintrontypes[introncopy]);
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Score = original->Score;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Score = original->Score;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Strand = original->Strand;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Strand = original->Strand;
		      
			  /* Computing remainder from frame value for copies 1,2 */
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Remainder = (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Frame;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Frame = 
			    (3 - (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Remainder)%3;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Remainder = (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Frame;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Frame = 
			    (3 - (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Remainder)%3;
						
			  
				  
			  /* The same group */
			  strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->Group,original->Group);
			  strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->Group,original->Group);
				  
			  /* Evidence flag activated */
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 1)->evidence = 1;
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons + 2)->evidence = 1;
			}
			/* (E). Doing the same for the original exon: */
			/* Creating copy exon: sharing sites */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->Acceptor = 
			    (external->evidence[a]->vSites + external->evidence[a]->nvSites);
			  (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Donor = 
			    (external->evidence[a]->vSites + external->evidence[a]->nvSites + 1);
				  
			/* Updating information about sites to the range 0..L-1 */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->offset1 = -COFFSET;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->offset2 = -COFFSET;
				  
			/* Setting frame values */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame = 0;
				  
			/* Copy some exon attributes */
			strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Type,utrintrontypes[introncopy]);
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->Score = original->Score;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->Strand = original->Strand;		      
	
			/* The same group */
			strcpy((external->evidence[a]->vExons + external->evidence[a]->nvExons)->Group,original->Group);

			/* Computing remainder from frame value */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->Remainder = (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame;
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->Frame = 
			    (3 - (external->evidence[a]->vExons + external->evidence[a]->nvExons)->Remainder)%3;
			
			/* Evidence flag activated */
			(external->evidence[a]->vExons + external->evidence[a]->nvExons)->evidence = 1;
			/* Updating and checking loop counters */
			external->evidence[a]->nvExons = (three)? 
			  external->evidence[a]->nvExons+3 : 
			  external->evidence[a]->nvExons+1;
			}
		      } /* End of if(Intron) */      
				  
		    
		    external->evidence[a]->nvSites = external->evidence[a]->nvSites + 2;
		    three = 0;
			  
		    if ((i + FRAMES) > MAXEVIDENCES)
		      printError("Too many annotations: increase MAXEVIDENCES definition");
			  
		    if ((external->evidence[a]->nvSites + (2*FRAMES)) > MAXSITESEVIDENCES)
		      printError("Too many site annotations: increase MAXEVIDENCES definition");
			  
		  } /* End of sorting checkpoint */
	      } /* End of feature_in_gene_model checkpoint */
	  }/* End of Strand checkpoint */
	} /* End of checkpoint for comments (#) */
    } /* End of while (input exons) */
  fclose(file);
  
  /* Obtain the number of different sequences */
  external->nSequences = external->locusNames->nextFree;

  /* Return the number of created exons (including replications) */
  for(i=0,j=0; j < external->nSequences; j++){ 
/*     sprintf(mess,"nvExons: %ld",external->evidence[j]->nvExons);printMess(mess); */
    i = i + external->evidence[j]->nvExons;
  }

  return(i);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>ReadGeneModel.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Acquiring the information to establish the allowed connections between
exon types, from the parameter file. Gene model might therefore be modified
by the user, changing/adding features, distances or switch group restriction on.
<br><p>
Gene model rules have this form: 
<br></p><p>
</p><center>
<table cellpadding="10" border="1">
<tbody><tr>
<td><font color="red">U<sub>1</sub> : U<sub>2</sub> : ... : U<sub>n</sub></font></td>
<td><font color="orange">D<sub>1</sub> : D<sub>2</sub> : ... : D<sub>m</sub></font></td>
<td><font color="blue">dmin : dmax  [block]</font></td>
</tr></tbody></table>
</center>

where <br>
<ul>
<li>
the list <font color="blue">(Upstream Compatible)</font> of types
U<sub>1</sub> : U<sub>2</sub> : ... : U<sub>n</sub> are features allowed to
connect in front of features in the list <font color="blue"> (Downstream Equivalent)</font>
D<sub>1</sub> : D<sub>2</sub> : ... : D<sub>m</sub>, as long as they match the
distances [dmin,dmax] requirement.
<br><p>
</p></li><li>
block flag in a rule means the restriction of having the same group is
switch on for 2 candidates to connect by using this assembly class.
</li><li>
Maximum distance may be skipped by using the keyword <font color="red">"Infinity"</font>.
</li></ul>
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void shareGeneModel(gparam** isochores, int nIsochores)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
To share the gene model information between several isochores by using
the same pointers to the dictionary of features and other arrays and
copying extra information.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long ReadGeneModel (FILE *file, dict *d,
                    int nc[], int ne[],
                    int UC[][MAXENTRY],
                    int DE[][MAXENTRY],
                    long md[], long Md[],
                    int block[])
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Parsing the gene model rules to extract for every feature this information:
lines (rules) where it was at the left part (upstream), at the right
(downstream). For every rule (class or line), to save the range of distances
allowed to connect and whether the restriction of having the same group
is raised or not. This information is stored at the dictionary data structure
and some extra structures such as UC, DE, nc, ne and distances arrays. If the option -F is activated, a couple of artificial rules with feature <tt>sGHOST</tt>
are introduced to force one complete gene prediction.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: ReadGeneModel                                                *
*                                                                        *
*   Reading the rules used to assemble best predicted genes              *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: ReadGeneModel.c,v 1.9 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Replicating the gene model rules for every isochore */
void shareGeneModel(gparam** isochores, int nIsochores)
{ 
  int i,j,k;
  int nTypes;
  
  /* Original gene model is loaded in the first isochore */
  nTypes = isochores[0]->D->nextFree; 
  
  /* Sharing global parameters for any isochore: i */
  for(i=1; i < nIsochores; i++)
    {
      isochores[i]->D      = isochores[0]->D; 
      isochores[i]->nc     = isochores[0]->nc; 
      isochores[i]->ne     = isochores[0]->ne; 
      isochores[i]->md     = isochores[0]->md;
      isochores[i]->Md     = isochores[0]->Md;
      isochores[i]->nclass = isochores[0]->nclass;
      
      /* Copying info for every feature/exon type */
      for(j=0; j < nTypes; j++)
		{
		  /* Frequency as left part on a rule (id. rule) */
		  for(k=0; k < isochores[i]->nc[j]; k++)
			isochores[i]->UC[j][k] = isochores[0]->UC[j][k];
		  
		  /* Frequency as right part on a rule (id. rule) */
		  for(k=0; k < isochores[i]->ne[j]; k++)
			isochores[i]->DE[j][k] = isochores[0]->DE[j][k];
		}
	  
      /* Copy info for every class: rules requiring group checkpoint */
      for(j=0; j < isochores[0]->nclass; j++)
		isochores[i]->block[j]  = isochores[0]->block[j];
    }
}

/* Loading the gene model rules to build correct genes */
/* Every rule is identified by the gm line where it has been found */
/* Returns how many rules have been loaded right */
long ReadGeneModel (FILE* file, dict* d,
                    int nc[], int ne[],
                    int UC[][MAXENTRY],
                    int DE[][MAXENTRY],
                    long md[], long Md[],
                    int block[])
{
  char line[MAXLINE];
  char lineCopy[MAXLINE];
  char *line1;
  char *line2;
  char *line3;
  char *line4;
  
  /* Identifier for feature (from dictionary) */
  int a;
  
  /* Identifier for class (assembling rule) */
  int nlines;
  
  char mess[MAXSTRING];
  char *t1;
  
  /* Format for gene model rules: 
     F1:F2:(...):Fn   F1:F2:(...):Fm dmin:dMax  [block] */
  
  /* Input lines from parameter file */
  nlines=0;
  while(fgets(line,MAXLINE,file)!=NULL)
    {
      /* For every line extracting features (upstream/downstream), */
      /* the minMax distances and the (optional) block */
      /* line number is the class/rule identifier */
      if (line[0] !='#' && line[0] !='\n')
	{
	  /* 0. Backup the line to display errors */
	  strcpy(lineCopy,line);
		  
	  /* 1. Splitting line into 4 parts: UC DE Dist block */
	  line1 = (char *) strtok(line," ");
	  line2 = (char *) strtok(NULL," ");
	  line3 = (char *) strtok(NULL," "); 
	  line4 = (char *) strtok(NULL," ");
	  	  
	    /* Three first columns are mandatory, last one is optional */
	    if (line1 == NULL || line2 == NULL || line3 == NULL)
	      {
		sprintf(mess,"Wrong format in gene model rule:\n%s",lineCopy);
		printError(mess);
	      }
		  
	    /* 2. Processing upstream compatible features list */
	    for ( t1 =(char *) strtok(line1,":");
		  t1 != NULL;
		  t1 = (char *) strtok(NULL, ":") )
	      { 
		/* Extracting and adding to the dictionary of types */
		a = setkeyDict(d,t1);
		/* Save: this feature appeared in the UC list of this rule */
		UC[a][nc[a]++] = nlines;
	      }
		  
	    /* 3. Processing downstream equivalent features list */
	    for ( t1 =(char *) strtok(line2,":");
		  t1 != NULL;
		  t1 = (char *) strtok(NULL, ":") )
	      { 
		/* Extracting and adding to the dictionary of types */
		a = setkeyDict(d,t1);
		/* Save: this feature appeared in the DE list of this rule */
		DE[a][ne[a]++]=nlines;
	      } 
		  
	    /* 4. Read the distances xx:yy [block] */
	    /* a) minimum distance */
	    t1 =(char *) strtok(line3,":");      
	    if (t1 == NULL)
	      {
		sprintf(mess,"Wrong distance range (min) in gene model rule:\n%s",lineCopy);
		printError(mess);
	      }     
	    md[nlines] = atol(t1); 
		  
	    /* b) maximum distance */
	    t1 = (char *) strtok(NULL, ":");      
	    if (t1 == NULL)
	      {
		sprintf(mess,"Wrong distance range (max) in gene model rule:\n%s",lineCopy);
		printError(mess);
	      }          
	    /* To forget the DMAX requirement use the string SINFI */
	    /* Extracting \n in case there aren't block word behind */
	    if (t1[strlen(t1)-1] == '\n') 
	      t1[strlen(t1)-1] = '\0';      
	    if (!(strcmp(t1,SINFI)))
	      Md[nlines] = INFI;
	    else
	      Md[nlines] = atol(t1); 
		  
	    /* 5. Read the block record (to preserve group)... if exists */
	    if (line4 != NULL) 
	      block[nlines] = BLOCK;
	    else 
	      block[nlines] = NONBLOCK;
		  
	    nlines++;
	  
	} /* End of if-comment */
    } /* Next rule to read */
  
  return(nlines);
}

/* Fill in the Gene Model with artificial lines to build only one gene */
/* Every rule is identified by the gm line where it has been found */
/* Returns how many rules have been loaded right */
long ForceGeneModel (dict* d,
                    int nc[], int ne[],
                    int UC[][MAXENTRY],
                    int DE[][MAXENTRY],
                    long md[], long Md[],
                    int block[])
{
  /* Identifier for feature (from dictionary) */
  int a;
  
  /* Identifier for class (assembling rule) */
  int nlines;
  
  printMess("Force one gene prediction");

  nlines = 0;
 
  /* 1. First+:Internal+     Internal+:Terminal+       20:40000 block */
  a = setkeyDict(d,"First+");
  UC[a][nc[a]++] = nlines;
  a = setkeyDict(d,"Internal+");
  UC[a][nc[a]++] = nlines;

  a = setkeyDict(d,"Internal+");
  DE[a][ne[a]++]=nlines;
  a = setkeyDict(d,"Terminal+");
  DE[a][ne[a]++]=nlines;

  md[nlines] = 20;
  Md[nlines] = 40000;
  block[nlines] = BLOCK;
  nlines++;

  /* 2. Terminal-:Internal-  First-:Internal-          20:40000 blockr */
  a = setkeyDict(d,"Terminal-");
  UC[a][nc[a]++] = nlines;
  a = setkeyDict(d,"Internal-");
  UC[a][nc[a]++] = nlines;

  a = setkeyDict(d,"First-");
  DE[a][ne[a]++]=nlines;
  a = setkeyDict(d,"Internal-");
  DE[a][ne[a]++]=nlines;

  md[nlines] = 20;
  Md[nlines] = 40000;
  block[nlines] = BLOCK;
  nlines++;
  
  /* 3. BEGIN+:BEGIN-      First+:Terminal-:Single+:Single-     0:Infinity */
  a = setkeyDict(d,sBEGINFWD);
  UC[a][nc[a]++] = nlines;
  a = setkeyDict(d,sBEGINRVS);
  UC[a][nc[a]++] = nlines;
  
  a = setkeyDict(d,"First+");
  DE[a][ne[a]++]=nlines;
  a = setkeyDict(d,"Terminal-");
  DE[a][ne[a]++]=nlines;
  a = setkeyDict(d,"Single+");
  DE[a][ne[a]++]=nlines;
  a = setkeyDict(d,"Single-");
  DE[a][ne[a]++]=nlines;
  
  md[nlines] = 0;
  Md[nlines] = INFI;
  nlines++;
  
  /* 4. Terminal+:First-:Single+:Single-     END+:END-      0:Infinity*/
  a = setkeyDict(d,"Terminal+");
  UC[a][nc[a]++] = nlines;
  a = setkeyDict(d,"First-");
  UC[a][nc[a]++] = nlines;
  a = setkeyDict(d,"Single+");
  UC[a][nc[a]++] = nlines;
  a = setkeyDict(d,"Single-");
  UC[a][nc[a]++] = nlines;
  
  a = setkeyDict(d,sENDFWD);
  DE[a][ne[a]++]=nlines;
  a = setkeyDict(d,sENDRVS);
  DE[a][ne[a]++]=nlines;
  
  md[nlines] = 0;
  Md[nlines] = INFI;
  nlines++;
 
  return(nlines);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>ReadParam.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Reading the statistical model to predict both signals and exons (scoring
functions) and the gene model rules which allowed connections between
exons according to their type and the distance between. Data is input from
a separate file (parameter file) to an array of isochore data structure.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void readLine(FILE *File, char* line)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Read one line of numerical values (maximum MAXLINE characters). Skip
comment lines (begin by '#') and empty lines.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void readHeader(FILE *File, char* line)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Read one line (name of some parameter) (maximum MAXLINE characters). Skip
comment lines (begin by '#') and empty lines. Headers are textual labels,
so user may modify them without being verified the changes.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void ReadProfile(FILE *RootFile, profile* p, char* signal)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Acquire statistics about signal prediction: definition of the position
weight array (length, offset, cutoff and Markov chain order profile)
and transition probabilities.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void ReadIsochore(FILE *RootFile, gparam* gp)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Read and save the information about signal/exon prediction in an specific isochore
(DNA region with a well-defined and biased G+C content):
<ul>
<li> C+G min/max percentages
</li><li> cutoff score for every type of exon
</li><li> coding potential score for every type of exon
</li><li> weight of coding potential score against signal score in the total score 
for every type of exon (from 0 to 1)
</li><li> exon weight parameter (correct the length of predicted genes) for every type of exon
</li><li> profiles (PWAs) to discover splicing and translation signals
</li><li> information about Markov chains measuring the coding potential
property in predicted exons (biased distribution of some oligonucleotides
in protein coding DNA) (Initial and transition matrices).
</li><li> Max number of donors per acceptor (building exons).
</li></ul>
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int readparam (char *name, gparam** isochores) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Main routine for the management of reading parameter file:
<ol>
<li> identifying the source<br>
(command line option P, enviroment var GENEID, default)
</li><li> number of isochores to read
</li><li> loading isochores information
</li><li> read the gene model rules for the assembly of predicted exons
</li></ol>
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)

</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: readparam                                                    *
*                                                                        *
*   Reading statistic parameters and gene construction model             *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: readparam.c,v 1.17 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

extern float NO_SCORE;
extern int PPT;
extern int BP;
extern int U12GTAG;
extern int U12ATAC;
extern int U2GCAG;
extern int U2GTA;
extern int U2GTG;
extern int U2GTY;
extern int SGE;
extern int PAS;
extern int BKGD_SUBTRACT_FLANK_LENGTH;
extern short SPLICECLASSES;
extern float U12_SPLICE_SCORE_THRESH;
extern float U12_EXON_SCORE_THRESH;
extern float U12EW;
extern float RSSMARKOVSCORE;
extern float RSSDON;
extern float RSSACC;
extern float EvidenceEW;
extern float EvidenceFactor;

/* Numeric values: read one line skipping comments and empty lines */
void readLine(FILE *File, char* line)
{
  char* res;
 
  res = fgets(line,MAXLINE,File);
  while((res !=NULL) && ((line[0]=='#')|| (line[0]=='\n')))
    res = fgets(line,MAXLINE,File);

  if (res == NULL)
    printError("Parameter file: unexpected end of reading");
}

/* Headers of values: read one line skipping comments and empty lines */
void readHeader(FILE* File, char* line)
{
  char* res;

  res = fgets(line,MAXLINE,File);
  while((res !=NULL) && ((line[0]=='#') || (line[0]=='\n')))
	res = fgets(line,MAXLINE,File);
  
  if (res == NULL)
    printError("Parameter file: unexpected end of reading");
}

void SetProfile(profile* p, FILE* RootFile, char* signal)
{
  int i,j,x,y;
  char line[MAXLINE];
  char mess[MAXSTRING];

  /* According to the order of Markov chain, select a different method */
  /* Position weight array: transition probabilities in every position */
  switch(p->order)
	{
	case 0:
	  /* 5 combinations / pos */
	  for(i=0; i < p->dimension; i++)  
		{
		  j = 0;

		  /* Reading A,C,G and T: creating N transition */
		  readLine(RootFile,line);
		  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j])))!=1)
			{
			  sprintf(mess,"Wrong format: Transition values in %s profile",
					  signal);
			  printError(mess);
			}
		  readLine(RootFile,line);
		  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+1])))!=1)
			{
			  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
			  printError(mess);
			}
		  readLine(RootFile,line);
		  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+2])))!=1)
			{
			  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
			  printError(mess);
			}
		  readLine(RootFile,line);
		  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+3])))!=1)
			{
			  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
			  printError(mess);
			}
		  /* Generating the N value */
		  p->transitionValues[i][j+4] = 
			(p->transitionValues[i][j] +
			p->transitionValues[i][j+1] +
			p->transitionValues[i][j+2] +
			p->transitionValues[i][j+3]) / 4;
		}
	  break;
	case 1:
	  /* 25 combinations / pos */
	  for(i=0; i < p->dimension; i++)  
		{
		  /* Reading AX,CX,GX and TX: creating XN */
		  for(j=0; j < p->dimensionTrans-5; j=j+5)
			{
			  readLine(RootFile,line);
			  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j])))!=1)
				{
				  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
				  printError(mess);
				}
			  readLine(RootFile,line);
			  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+1])))!=1)
				{
				  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
				  printError(mess);
				}
			  readLine(RootFile,line);
			  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+2])))!=1)
				{
				  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
				  printError(mess);
				}
			  readLine(RootFile,line);
			  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+3])))!=1)
				{
				  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
				  printError(mess);
				}
			  /* Generating the XN value every iteration: AN,CN,GN,TN */
			  p->transitionValues[i][j+4] = 
				(p->transitionValues[i][j] +
				 p->transitionValues[i][j+1] +
				 p->transitionValues[i][j+2] +
				 p->transitionValues[i][j+3]) / 4;
			}
		  
		  /* Creating NA,NC,NG,NT transition values */
		  for(x=0; x < 4; x++)
			{
			   p->transitionValues[i][j+x] =  
				 (p->transitionValues[i][x] +
				  p->transitionValues[i][5+x] +
				  p->transitionValues[i][10+x] +
				  p->transitionValues[i][15+x]) / 4;
			}

		  /* Creating the value NN */
		  p->transitionValues[i][j+4] =
			(p->transitionValues[i][j] +
			 p->transitionValues[i][j+1] +
			 p->transitionValues[i][j+2] +
			 p->transitionValues[i][j+3]) / 4;
		}
	  break;
	case 2:
	  /* 125 combinations / pos: there are "dimension" positions */
	  for(i=0; i < p->dimension; i++) 
		{
		  /* Reading AXX,CXX,GXX,TXX and creating ANX,CNX,GNX,TNX */
		  for(j=0; j < p->dimensionTrans-25; j=j+25)
			{
			  /* 20 = 5^order - 5 */
			  for(y=0; y < 20; y=y+5)
				{
				  readLine(RootFile,line);
				  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+y])))!=1)
					{
					  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
					  printError(mess);
					}
				  readLine(RootFile,line);
				  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+1+y])))!=1)
					{
					  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
					  printError(mess);
					}
				  readLine(RootFile,line);
				  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+2+y])))!=1)
					{
					  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
					  printError(mess);
					}
				  readLine(RootFile,line);
				  if ((sscanf(line,"%*d %*s %f", &(p->transitionValues[i][j+3+y])))!=1)
					{
					  sprintf(mess,"Wrong format: Transition values in %s profile",signal);
					  printError(mess);
					}
				  /* Generating the XXN value (5th value): XAN,XCN,XGN,XTN */
				  p->transitionValues[i][j+4+y] = 
					(p->transitionValues[i][j+y] +
					 p->transitionValues[i][j+1+y] +
					 p->transitionValues[i][j+2+y] +
					 p->transitionValues[i][j+3+y]) / 4;
				}
			  
			  /* Creating XNA,XNC,XNG,XNT */
			  for(x=0; x < 4; x++)
				{
				  p->transitionValues[i][j+y+x] =  
					(p->transitionValues[i][j+x] +
					 p->transitionValues[i][j+5+x] +
					 p->transitionValues[i][j+10+x] +
					 p->transitionValues[i][j+15+x]) / 4;
				}
			  
			  /* Creating the value XNN */
			  p->transitionValues[i][j+4+y] =
				(p->transitionValues[i][j+y] +
				 p->transitionValues[i][j+1+y] +
				 p->transitionValues[i][j+2+y] +
				 p->transitionValues[i][j+3+y]) / 4;			  
			}
		  
		  /* Creating NAX,NCX,NGX,NTX (j=100)*/
		  for(y=0; y < 20; y=y+5)
			{
			  /* Creating NAX... */
			  for(x=0; x < 4; x++)
				{
				  p->transitionValues[i][j+y+x] =  
					(p->transitionValues[i][y+x] +
					 p->transitionValues[i][25+y+x] +
					 p->transitionValues[i][50+y+x] +
					 p->transitionValues[i][75+y+x]) / 4;
				}
			  /* Computing NAN (x=4)*/
			  p->transitionValues[i][j+y+x] = 
				(p->transitionValues[i][j+y] + 
				 p->transitionValues[i][j+y+1] + 
				 p->transitionValues[i][j+y+2] +
				 p->transitionValues[i][j+y+3]) / 4;
			}

		  /* Creating NNX (j=100,y=20)*/
		  for(x=0; x < 4; x++)
			{
			  p->transitionValues[i][j+y+x] = 
				(p->transitionValues[i][j+x] +
				 p->transitionValues[i][j+5+x] +
				 p->transitionValues[i][j+10+x] +
				 p->transitionValues[i][j+15+x]) /4;
			}

		  /* Finally, creating NNN (j=100,y=20,x=4) */
		  p->transitionValues[i][j+y+x] = 
			(p->transitionValues[i][j+y] +
			 p->transitionValues[i][j+y+1] +
			 p->transitionValues[i][j+y+2] +
			 p->transitionValues[i][j+y+3]) /4;
		}
	  break;
	default:
	  printError("Sorry, Markov order higher than 2 not implemented yet");
	  break;
	}
}

/* Read information useful to predict Start codons, donors, stop codons */
/* H parameter: 0 for not reading header, 1 for reading the header */
void ReadProfile(FILE* RootFile, profile* p, char* signal, int H)
{
  char line[MAXLINE];
  char mess[MAXSTRING];
  int numProfileParams = 0;
  p->afactor = 0;
  p->bfactor = 1;
  p->acc_context = ACCEPTOR_CONTEXT;
  p->dist = MIN_U12BPACC_DIST;
  p->opt_dist = OPT_U12BP_DIST;
  p->penalty_factor = (float) U12BP_PENALTY_SCALING_FACTOR;

  /* Definition parameters: Length, offset, cutoff and order (Markov chain) */
  if (H==1)
	readHeader(RootFile,line);

  readLine(RootFile,line);
  numProfileParams = sscanf(line,"%d %d %f %d %f %f %d %d %d %f", 
			    &(p->dimension),
			    &(p->offset), 
			    &(p->cutoff),
			    &(p->order),
			    &(p->afactor),
			    &(p->bfactor),
			    &(p->acc_context),
			    &(p->dist),
			    &(p->opt_dist),
			    &(p->penalty_factor)
			    );
  if (numProfileParams<4)
	{
	  sprintf(mess,"Wrong format: Definition parameters in %s profile",signal);
	  printError(mess);
	}
  if (numProfileParams<6)
	{
	  p->afactor = 0;
	  p->bfactor = 1;
	}
   if (numProfileParams<6)
	{
	  p->afactor = 0;
	  p->bfactor = 1;
	}
   if (numProfileParams<6)
	{
	  p->afactor = 0;
	  p->bfactor = 1;
	}

  /* Memory to allocate the data with these fixed dimensions */
  RequestMemoryProfile(p);
  
  /* Useful to check everything is OK */
  PrintProfile(p,signal);
  
  /* Prepare and read values */
  SetProfile(p,RootFile,signal);
}

/* Read information useful to predict Acceptor splice sites */
void ReadProfileSpliceSites(FILE* RootFile, gparam* gp)
{
  char line[MAXLINE];
  char mess[MAXSTRING];
  char header[MAXSTRING];
  profile* p;
  int u12bp=0;
  int u12gtagAcc=0;
  int u12atacAcc=0;
  int u12gtagDon=0;
  int u12atacDon=0;


  /* A. Optional profiles: U12GTAG, U12ATAC Donor, acceptor and branch points 
  and U2 branch points and Poly Pyrimidine Tract */
  
  readHeader(RootFile,line);
  if ((sscanf(line,"%s",header))!=1)
	{
	  sprintf(mess,"Wrong format: header in optional profile for splice sites");
	  printError(mess);
	}

  while(strcasecmp(header,sprofileACC))
	{ 
	
	/* Read optional profiles: sprofilePPT,sprofileBP,sprofileU12BP,sprofileU12gtagACC,sprofileU12atacACC */ 

	  if (!strcasecmp(header,sprofileU12BP))
		{
		  	u12bp++;

		  	/* Reading the U12 Branch Point profile */
		  	p = gp->U12BranchPointProfile;
		  	ReadProfile(RootFile, p, sBP, 0);
		}
	  	else
		  {
		  	if (!strcasecmp(header,sprofileU12gtagACC))
			  {
			  	u12gtagAcc++;

			  	/* Reading the U12gtag acceptor profile */
			  	p = gp->U12gtagAcceptorProfile;
			  	ReadProfile(RootFile, p, sACC, 0);
			  }
			  else
				{
			  	  if (!strcasecmp(header,sprofileU12atacACC))
					{	
				  	  u12atacAcc++;

				  	  /* Reading the U12atac acceptor profile */
				  	  p = gp->U12atacAcceptorProfile;
				  	  ReadProfile(RootFile, p, sACC, 0);
					}
					else
					  {
						if (!strcasecmp(header,sprofilePPT))
						  {
					  		/* Switch on the acceptor prediction using PPTs */
					  		PPT++;

					  		/* Reading the Poly Pyrimidine Tract profile */
					  		p = gp->PolyPTractProfile;
					  		ReadProfile(RootFile, p, sPPT, 0);
						  }
				  		  else
							{
					   		  if (!strcasecmp(header,sprofileBP))
								{
						  		  /* Switch on the acceptor prediction using BPs */
						  		  BP++;

						  		  /* Reading the Branch Point profile */
						  		  p = gp->BranchPointProfile;
						  		  ReadProfile(RootFile, p, sBP, 0);
								}
					  			else
								  {
						  			sprintf(mess,"Wrong format: profile name %s \n\tis not admitted for acceptors [only %s, %s, %s, %s, %s or %s]",
								  	header, sprofileACC, sprofilePPT, sprofileBP, sprofileU12BP, sprofileU12gtagACC, sprofileU12atacACC);
						  			printError(mess);
								  }
							}
					  }
				}
		  }

	  /* Next profile for acceptor site */
	  readHeader(RootFile,line);
	  if ((sscanf(line,"%s",header))!=1)
		{
		  sprintf(mess,"Wrong format: header in optional profile for acceptor sites");
		  printError(mess);
		}
	}

  /* Reading the Acceptor site profile */
  p = gp->AcceptorProfile;
  ReadProfile(RootFile, p, sACC, 0);
  
  readHeader(RootFile,line);
  if ((sscanf(line,"%s",header))!=1)
    {
      sprintf(mess,"Wrong format: header in optional profile for splice sites");
      printError(mess);
    }

  /* Read optional profiles: sprofileU12gtagDON,sprofileU12atacDON */
  
  while(strcasecmp(header,sprofileDON))
    { 

      if (!strcasecmp(header,sprofileU12gtagDON))
	{

	  u12gtagDon++;

	  /* Reading the U12gtag donor profile */
	  p = gp->U12gtagDonorProfile;
	  ReadProfile(RootFile, p, sDON, 0);
	}
      else
	{
	  if (!strcasecmp(header,sprofileU12atacDON))
	    {

	      u12atacDon++;

	      /* Reading the U12atac donor profile */
	      p = gp->U12atacDonorProfile;
	      ReadProfile(RootFile, p, sDON, 0);
	    }
	  else
	    {
	      if (!strcasecmp(header,sprofileU2gcagDON))
		{

		  U2GCAG++;

		  /* Reading the U2gcag donor profile */
		  p = gp->U2gcagDonorProfile;
		  ReadProfile(RootFile, p, sDON, 0);
		}
	      else
		{
		  if (!strcasecmp(header,sprofileU2gtaDON))
		    {

		      U2GTA++;

		      /* Reading the U2gta donor profile */
		      p = gp->U2gtaDonorProfile;
		      ReadProfile(RootFile, p, sDON, 0);
		    }
		  else
		    {
		      if (!strcasecmp(header,sprofileU2gtgDON))
			{

			  U2GTG++;

			  /* Reading the U2gtg donor profile */
			  p = gp->U2gtgDonorProfile;
			  ReadProfile(RootFile, p, sDON, 0);
			}
		      else
			{
		  	  if (!strcasecmp(header,sprofileU2gtyDON))
			    {

			      U2GTY++;

			      /* Reading the U2gty donor profile */
			      p = gp->U2gtyDonorProfile;
			      ReadProfile(RootFile, p, sDON, 0);
			    }
			  else
			    {		  
			      sprintf(mess,"Wrong format: profile name %s \n\tis not admitted for donors [only %s, %s, %s, %s, %s, %s or %s]",
				      header, sprofileDON, sprofileU12gtagDON, sprofileU12atacDON,sprofileU2gcagDON,sprofileU2gtaDON,sprofileU2gtgDON,sprofileU2gtyDON);
			      printError(mess);		
			    }
	  		}
		    }
		}
	    }
	}
      /* Next profile for donor site */
      readHeader(RootFile,line);
      if ((sscanf(line,"%s",header))!=1)
	{
	  sprintf(mess,"Wrong format: header in optional profile for donor sites");
	  printError(mess);
	}
    }

  /* Reading the Donor site profile */
  p = gp->DonorProfile;
  ReadProfile(RootFile, p, sDON, 0);
  
  /* Switch on the site prediction of U12gtag and U12atac introns */
  if (u12bp && u12gtagAcc && u12gtagDon){ U12GTAG++;SPLICECLASSES++;}
  if (u12bp && u12atacAcc && u12atacDon){ U12ATAC++;SPLICECLASSES++;}
  
}

/* Read information about signal and exon prediction in one isochore */
/* - isochores are specific DNA regions according to the G+C content - */
void ReadIsochore(FILE* RootFile, gparam* gp)
{
  float lscore;       
  int OligoLength_1;
  int i,j,f;
  char line[MAXLINE];
  char mess[MAXSTRING];
  char header[MAXSTRING];
  
  /* 1. read boundaries of isochores */
  readHeader(RootFile,line);
  readLine(RootFile,line);

  if ((sscanf(line,"%d %d\n", 
			  &(gp->leftValue),
			  &(gp->rightValue)))!=2)
    printError("Wrong format: isochore boundaries (G+C percent)");

  sprintf(mess,"Isochores boundaries(min/max percentage): %d,%d", 
		  gp->leftValue,
		  gp->rightValue);
  printMess(mess); 

  /* 2. read cutoff (final score) to accept one predicted exon */
  readHeader(RootFile,line);
  readLine(RootFile,line);

  if ((sscanf(line,"%f %f %f %f %f\n",
			  &(gp->Initial->ExonCutoff),
			  &(gp->Internal->ExonCutoff),
			  &(gp->Terminal->ExonCutoff),
	                  &(gp->Single->ExonCutoff),
			  &(gp->utr->ExonCutoff)))< 4)
    printError("Wrong format: exon score cutoffs (number/type)");  

  sprintf(mess,"Exon cutoffs: \t%9.3f\t%9.3f\t%9.3f\t%9.3f\t%9.3f",
		  gp->Initial->ExonCutoff,
		  gp->Internal->ExonCutoff,
		  gp->Terminal->ExonCutoff,
	          gp->Single->ExonCutoff,
	          gp->utr->ExonCutoff);
  printMess(mess); 

  /* 3. read cutoff (potential coding score) to accept one predicted exon */
  readHeader(RootFile,line);
  readLine(RootFile,line);
  if ((sscanf(line,"%f %f %f %f\n",     
			  &(gp->Initial->OligoCutoff),
			  &(gp->Internal->OligoCutoff),
			  &(gp->Terminal->OligoCutoff),
			  &(gp->Single->OligoCutoff)))!=4)
    printError("Wrong format: potential coding score cutoffs (number/type)");  
  
  sprintf(mess,"Oligo cutoffs: \t%9.3f\t%9.3f\t%9.3f\t%9.3f",
		  gp->Initial->OligoCutoff,
		  gp->Internal->OligoCutoff,
		  gp->Terminal->OligoCutoff,
		  gp->Single->OligoCutoff);
  printMess(mess); 

  /* 4. Weight of signals in final exon score */
  readHeader(RootFile,line);
  readLine(RootFile,line);
  if ((sscanf(line,"%f %f %f %f %f\n",
			  &(gp->Initial->siteFactor),
			  &(gp->Internal->siteFactor),
			  &(gp->Terminal->siteFactor),
			  &(gp->Single->siteFactor),
			  &(gp->utr->siteFactor)))<4)
	printError("Wrong format: weight of signal scores (number/type)");  
  
  sprintf(mess,"Site factors: \t%9.2f\t%9.2f\t%9.2f\t%9.2f\t%9.2f",
		  gp->Initial->siteFactor,
		  gp->Internal->siteFactor,
		  gp->Terminal->siteFactor,
	          gp->Single->siteFactor,
	          gp->utr->siteFactor);
  printMess(mess); 

  /* 5. Weight of coding potential in final exon score */
  readHeader(RootFile,line);
  readLine(RootFile,line);
  if ((sscanf(line,"%f %f %f %f\n",
			  &(gp->Initial->exonFactor),
			  &(gp->Internal->exonFactor),
			  &(gp->Terminal->exonFactor),
			  &(gp->Single->exonFactor)))<4)
	printError("Wrong format: weight of coding potential scores (number/type)");  
  
  sprintf(mess,"Exon factors: \t%9.2f\t%9.2f\t%9.2f\t%9.2f",
		  gp->Initial->exonFactor,
		  gp->Internal->exonFactor,
		  gp->Terminal->exonFactor,
		  gp->Single->exonFactor);
  printMess(mess); 

  /* 6. Weight of homology information in final exon score */
  readHeader(RootFile,line);
  readLine(RootFile,line);
  if ((sscanf(line,"%f %f %f %f %f\n",
			  &(gp->Initial->HSPFactor),
			  &(gp->Internal->HSPFactor),
			  &(gp->Terminal->HSPFactor),
			  &(gp->Single->HSPFactor),
			  &(gp->utr->HSPFactor)))<4)

	printError("Wrong format: weight of homology scores (number/type)");  
  
  sprintf(mess,"HSP factors: \t\t%9.2f\t%9.2f\t%9.2f\t%9.2f\t%9.2f",
		  gp->Initial->HSPFactor,
		  gp->Internal->HSPFactor,
		  gp->Terminal->HSPFactor,
		  gp->Single->HSPFactor,
		  gp->utr->HSPFactor);
  printMess(mess); 

  /* 7. read weights to correct the score of exons after general cutoff */
  readHeader(RootFile,line);
   if ((sscanf(line,"%s",header))!=1)
		{
		  sprintf(mess,"Wrong format: header for exon weights and optional U12 score threshold");
		  printError(mess);
		}
  while(strcasecmp(header,sExon_weights)&& strcmp(header,"Exon_weigths"))
  { 
	 /* 1. Read RSSMARKOVSCORE for markov score to assign non-exonic recursively spliced elements */
	if(!strcasecmp(header,sRSSMARKOVSCORE)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(RSSMARKOVSCORE)))!=1)
			printError("Wrong format: RSSMARKOVSCORE value scores (number/type)");  

		  sprintf(mess,"RSSMARKOVSCORE: \t%9.2f",RSSMARKOVSCORE);
		  printMess(mess);
	}
	 /* 1. Read Evidence Exon Weight */
	if(!strcasecmp(header,sEVIDENCEW)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(EvidenceEW)))!=1)
			printError("Wrong format: EvidenceExonWeight value (number/type)");  

		  sprintf(mess,"EvidenceExonWeight: \t%9.2f",EvidenceEW);
		  printMess(mess);
	}
	 /* 1. Read Evidence Exon Factor */
	if(!strcasecmp(header,sEVIDENCEF)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(EvidenceFactor)))!=1)
			printError("Wrong format: EvidenceFactor value (number/type)");  

		  sprintf(mess,"EvidenceFactor: \t%9.2f",EvidenceFactor);
		  printMess(mess);
	}
	 /* 1. Read RSS_Donor_Score_Cutoff */
	if(!strcasecmp(header,sRSS_DONOR_SCORE_CUTOFF)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(RSSDON)))!=1)
			printError("Wrong format: RSSDON value scores (number/type)");  

		  sprintf(mess,"RSSDON: \t%9.2f",RSSDON);
		  printMess(mess);
	}
	 /* 1. Read RSSMARKOVSCORE for markov score to assign non-exonic recursively spliced elements */
	if(!strcasecmp(header,sRSS_ACCEPTOR_SCORE_CUTOFF)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(RSSACC)))!=1)
			printError("Wrong format: RSSACC value scores (number/type)");  

		  sprintf(mess,"RSSACC: \t%9.2f",RSSACC);
		  printMess(mess);
	}
	 /* 1. Read U12_SPLICE_SCORE_THRESH for sum of U12 donor and acceptor splice scores */
	if(!strcasecmp(header,sU12_SPLICE_SCORE_THRESH)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(U12_SPLICE_SCORE_THRESH)))!=1)
			printError("Wrong format: U12_SPLICE_SCORE_THRESH value scores (number/type)");  

		  sprintf(mess,"U12_SPLICE_SCORE_THRESH: \t%9.2f",
				  U12_SPLICE_SCORE_THRESH);
		  printMess(mess);
	}
	 /* 1. Read U12_EXON_SCORE_THRESH for sum of U12 donor and acceptor exon scores */
	if(!strcasecmp(header,sU12_EXON_SCORE_THRESH)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(U12_EXON_SCORE_THRESH)))!=1)
			printError("Wrong format: U12_EXON_SCORE_THRESH value scores (number/type)");  

		  sprintf(mess,"U12_EXON_SCORE_THRESH: \t%9.2f",
				  U12_EXON_SCORE_THRESH);
		  printMess(mess);
	}
	 /* 1. Read U12_EXON_WEIGHT, an additional exon weight that applies to exons flanking U12 introns */
	if(!strcasecmp(header,sU12_EXON_WEIGHT)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%f\n", &(U12EW)))!=1)
			printError("Wrong format: U12_EXON_WEIGHT value score (number/type)");  

		  sprintf(mess,"U12_EXON_WEIGHT: \t%9.2f",
				  U12EW);
		  printMess(mess);
	}
	readHeader(RootFile,line);
	if ((sscanf(line,"%s",header))!=1)
		{
		  sprintf(mess,"Wrong format: header for exon weights");
		  printError(mess);
		}
  }
  readLine(RootFile,line);
  if ((sscanf(line,"%f %f %f %f %f\n",
			  &(gp->Initial->ExonWeight),
			  &(gp->Internal->ExonWeight),
			  &(gp->Terminal->ExonWeight),
			  &(gp->Single->ExonWeight),
			  &(gp->utr->ExonWeight)))<4)
    printError("Wrong format: exon weight values (number/type)");  

  sprintf(mess,"Exon weights: \t%9.3f\t%9.3f\t%9.3f\t%9.3f\t%9.3f",
		  gp->Initial->ExonWeight,
		  gp->Internal->ExonWeight,
		  gp->Terminal->ExonWeight,
		  gp->Single->ExonWeight,
		  gp->utr->ExonWeight);
  printMess(mess);

 
  /* 8. Read splice site profiles */
  /* (a).start codon profile */
  ReadProfile(RootFile, gp->StartProfile , sSTA,1);

  /* (b).acceptor and donor site profiles */
  ReadProfileSpliceSites(RootFile, gp);

  /* (c).donor site profile */
  /* ReadProfile(RootFile, gp->DonorProfile , sDON,1); */

  /* (d).stop codon profile */
  ReadProfile(RootFile, gp->StopProfile , sSTO,1);
  
  /* 9. read coding potential log-likelihood values (Markov chains) */
  readHeader(RootFile,line);   
  if ((sscanf(line,"%s",header))!=1)
    {
      sprintf(mess,"Wrong format: header ");
      printError(mess);
      printMess(header);
    }


  while(strcasecmp(header,sMarkov)&&strcasecmp(header,"Markov_oligo_logs_file"))
    {
      /* printMess(header); */
      
      
      if (!strcasecmp(header,sprofilePolyA))
	{

	  PAS++;
	  printMess("Reading PolyA Signal Profile");
	  /* Reading the U2gty donor profile */
	  ReadProfile(RootFile, gp->PolyASignalProfile, sPOL, 0);
	  
	}
      
      readHeader(RootFile,line);
      if ((sscanf(line,"%s",header))!=1)
	{
	  sprintf(mess,"Wrong format: header ");
	  printError(mess);
	  printMess(header);
	}
  }      
  /* Next profile for Markov order */
  readLine(RootFile,line);

  if ((sscanf(line,"%d", &(gp->OligoLength)))!=1)
    printError("Wrong format: oligonucleotide length");

  sprintf(mess,"Oligonucleotide (word) length: %d",gp->OligoLength);
  printMess(mess);

  /* (a). Initial probability matrix */
  printMess("Reading Markov Initial likelihood matrix");

  /* Computing the right number of initial values to read */      
  gp->OligoDim=(int)pow((float)4,(float)gp->OligoLength);

  sprintf(mess,"Used oligo array size: %ld",gp->OligoDim * 3);
  printMess(mess);

  readHeader(RootFile,line);
  for(j = 0; j < gp->OligoDim * 3; j++)
    { 
      readLine(RootFile,line); 
      if ((sscanf(line, "%*s %d %d %f", &i, &f, &lscore))!=3)
        {
          sprintf(mess, "Wrong format/nunber (%s): Initial Markov value", line);
          printError(mess);
        }
      gp->OligoLogsIni[f][i]=lscore;
    }

  /* (b). Transition probability matrix */
  printMess("Reading Markov Transition likelihood matrix");

  OligoLength_1= gp->OligoLength + 1;
  gp->OligoDim_1=(int)pow((float)4,(float)OligoLength_1);

  sprintf(mess,"Used oligo array size: %ld",gp->OligoDim_1 * 3);
  printMess(mess);

  readHeader(RootFile,line);
  for(j = 0; j < gp->OligoDim_1 * 3; j++)
    { 
      readLine(RootFile,line); 
      if ((sscanf(line, "%*s %d %d %f", &i, &f, &lscore))!=3)
        {
          sprintf(mess, "Wrong format/number (%s): Transition Markov value", line);
          printError(mess);
        }
      gp->OligoLogsTran[f][i]=lscore;
    }

  /* 10. read maximum number of donors per acceptor site (BuildExons) */
  readHeader(RootFile,line);
  readLine(RootFile,line); 
  
  if ((sscanf(line,"%d", &(gp->MaxDonors)))!=1)
    printError("Bad format: MaxDonors value");   
    
  sprintf(mess,"Maximum donors by acceptor = %d\n", gp->MaxDonors);
  printMess(mess);
}

/* Read the input of statistics data model */
int readparam (char* name, gparam** isochores)
{
  FILE* RootFile;
  char* Geneid;
  char ExternalFileName[FILENAMELENGTH];

  int i;
  char line[MAXLINE];
  char mess[MAXSTRING];
  char header[MAXSTRING];
  int nIsochores;

  /* 0. Select parameters filename for reading it */
  /* Filename must be: option P, env.var GENEID or default (none) */
  Geneid=getenv("GENEID");

  /* (a) Using -P option */
  if (strcmp(PARAMETERFILE,name))
	{
	  sprintf(mess,"Loading parameter file by using -P option: %s",name);
	  if ((RootFile = fopen(name,"rb"))==NULL)
		printError("Parameter file (-P) can not be open to read");
	}
  /* (b) Using GENEID environment var */
  else
    if (Geneid)
      {
        sprintf(mess,"Loading parameter file by using GENEID (env. var): %s",Geneid);
		sprintf(ExternalFileName,"%s", Geneid);
		if ((RootFile = fopen(ExternalFileName,"rb"))==NULL) 
          printError("Parameter file (GENEID env.var) can not be open to read");
      }
  /* (c) Using default parameter file */
    else
      {
        sprintf(mess,"Loading parameter file default");
		if ((RootFile = fopen(name,"rb"))==NULL)
          printError("Parameter file (default) can not be open to read");
      }

  /* rootfile will be the parameter file handle descriptor */
  printMess(mess);

  /* 1. Read NO_SCORE penalty for nucleotides not supported by homology */
  readHeader(RootFile,line);
  readLine(RootFile,line);
  if ((sscanf(line,"%f\n",
			  &(NO_SCORE)))!=1)
	printError("Wrong format: NO_SCORE value scores (number/type)");  
  
  sprintf(mess,"NO_SCORE: \t%9.2f",
		  NO_SCORE);
  printMess(mess);
  /* BKGD_SUBTRACT_FLANK_LENGTH */


  /* 2. Read the number of isochores */
  readHeader(RootFile,line);
  if ((sscanf(line,"%s",header))!=1)
		{
		  sprintf(mess,"Wrong format: header for number of isochores");
		  printError(mess);
		}
  while(strcasecmp(header,sNUMISO))
  { 
    if(!strcasecmp(header,sBKGD_SUBTRACT_FLANK_LENGTH)){
		  readLine(RootFile,line);
		  if ((sscanf(line,"%d\n", &(BKGD_SUBTRACT_FLANK_LENGTH)))!=1)
			printError("Wrong format: BKGD_SUBTRACT_FLANK_LENGTH value (integer)");  

		  sprintf(mess,"BKGD_SUBTRACT_FLANK_LENGTH: \t%d",
				  BKGD_SUBTRACT_FLANK_LENGTH);
		  printMess(mess);
	}
	readHeader(RootFile,line);
	if ((sscanf(line,"%s",header))!=1)
		{
		  sprintf(mess,"Wrong format: header for number of isochores");
		  printError(mess);
		}
  }
  readLine(RootFile,line);
  if ((sscanf(line,"%d\n", &(nIsochores)))!=1)
	printError("Wrong format: Number of isochores");
    
  sprintf(mess,"Number of isochores: %d", nIsochores);
  printMess(mess);

  if (nIsochores > MAXISOCHORES || !(nIsochores>0))
    printError("Wrong value: number of isochores(MAXISOCHORES)");

  /* 3. Reading every one of the isochores */
  for(i=0; i<nIsochores; i++)
    {
      sprintf(mess,"Reading isochore %d", i+1);
      printMess(mess);
      ReadIsochore(RootFile,isochores[i]);
    }

  /* 4. Reading the GeneModel */
  readHeader(RootFile,line);
  
  /* Ready to update dictionary of exon types */
  resetDict(isochores[0]->D);
  printMess("Dictionary ready to acquire information");
   
  if (SGE)
	{
	  printMess("Using an internal Gene Model");
	  isochores[0]->nclass = ForceGeneModel(isochores[0]->D,
											isochores[0]->nc,
											isochores[0]->ne,
											isochores[0]->UC,
											isochores[0]->DE,
											isochores[0]->md,
											isochores[0]->Md,
											isochores[0]->block);
	  
	  sprintf(mess,"%d Gene Model rules have been read and saved\n",
			  isochores[0]->nclass);
	  printMess(mess);   
	}
  else
	{
	  printMess("Reading Gene Model rules");
	  isochores[0]->nclass = ReadGeneModel(RootFile,
										   isochores[0]->D,
										   isochores[0]->nc,
										   isochores[0]->ne,
										   isochores[0]->UC,
										   isochores[0]->DE,
										   isochores[0]->md,
										   isochores[0]->Md,
										   isochores[0]->block);
	  
	  sprintf(mess,"%d Gene Model rules have been read and saved\n",
			  isochores[0]->nclass);
	  printMess(mess);   
	}

  /* Replication of gene model information for each isochore */
  shareGeneModel(isochores, nIsochores);

  return(nIsochores);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>ReadSequence.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Reading DNA sequences, placing them in a previously allocated string which
will post-processed (reverse and complement) then. More than one sequence
is allowed to be in the input file but always respecting the FASTA format.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long analizeFile(char* SequenceFile)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Read the size of the input file to estimate the size of its DNA sequence.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int IniReadSequence(FILE* seqfile, char* line)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Reading the locusname of first DNA sequence in the input file. <font color="red">
(Remember this file is allowed to contain more than one fasta sequence)</font>
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int ReadSequence (FILE* seqfile,
                  char* Sequence,
                  char* nextLocus)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Reading the current sequence and get the locus name from the next sequence
until there are not more sequences in the input file. <font color="red">(Multiple
string locus names and dynamic length of fasta lines are allowed)</font>
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)

</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: ReadSequence                                                 *
*                                                                        *
*   Reading input sequences of DNA in fasta format                       *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: ReadSequence.c,v 1.8 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

extern int VRB;

/* Predicting the length of a sequence before loading it */
long analizeFile(char* SequenceFile)
{
  struct stat *buf;
  long size;

  if ((buf = (struct stat*) malloc(sizeof(struct stat))) == NULL)
    printError("Not enough memory: analizing input sequence file"); 

  if (stat(SequenceFile,buf) != 0)
    printError("Impossible to access sequence file");

  /* Size (bytes) of this file */
  size = (long)buf->st_size;
  
  if (size == 0)
    printError("Empty input sequence file!");

  free(buf);

  return(size);
}

/* Get the header of the first DNA sequence (Name) */
/* The sequence file is allowed to contain more than one fasta sequence */
int IniReadSequence(FILE* seqfile, char* line)
{
  int res;
  char sAux[MAXSTRING];
  char cAux;

  /* Fasta format: >string1_string2...stringn \n ctacgatcgacg... */
  /* Searching ">" */
  res = fscanf(seqfile,"%c",&cAux);

  if ((res == -1) || cAux != '>')
	printError("Problems reading locusname (>)");

  /* Get locus name */
  res = fscanf(seqfile,"%s",sAux);
  if (res==-1)
	printError("Problems reading locusname");
  else
    strcpy(line,sAux);

  /* Jumping to the first fasta line (skipping the \n) */
  res = fscanf(seqfile,"%c",&cAux);

  while((cAux != '\n') && (res == 1))
    {
	  res = fscanf(seqfile,"%c",&cAux);
      if (res==-1)
		printError("Problems reading locusname");
    }
  
  if (res == EOF)
	printError("Problems reading locusname: unexpected end");
  
  return(res);
}

/* Reading content of current DNA sequence and the header of next one */
int ReadSequence (FILE* seqfile, char* Sequence, char* nextLocus)
{
  long pos;
  int res;
  char mess[MAXSTRING];
  char cAux;
  
  /* 1. Reading the current fasta sequence */
  /* fasta format = "atcgata...atta\n" */
  pos = 0;
  res = fscanf(seqfile,"%s\n",Sequence);
  while((res != EOF) && (Sequence[pos] != '>'))
    { 
      /* chars read = previous reading + current line */
      pos = pos + strlen(Sequence + pos);
      res = fscanf(seqfile,"%s",Sequence + pos);
      
      if (VRB && !(pos % MESSAGE_FREQ))
		{
          sprintf(mess, "...%ld",pos);
          printReadingInfo(mess);
		}
    }
  /* Repeat until the beginning of the next sequence is reached ">" */

  /* 2. Starting next Sequence */
  if (res != EOF)
    {
	  /* Forget every position after "pos" */
	  Sequence[pos]='\0';

      /* Delete '>' from the last read line */
	  nextLocus[0] = '\0';
      strcpy(nextLocus,Sequence+pos+1);

      /* Jumping until \n of the first fasta line */
      res = fscanf(seqfile,"%c",&cAux);
	  while((cAux != '\n') && (res == 1))
		{
		  res = fscanf(seqfile,"%c",&cAux);
		  if (res==-1)
			printError("Problems reading locusname");
		}
      
      if (res == EOF)
		printError("Problems reading locusname: unexpected end");
    }

  return(res);
}

```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>ReadHSP.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Read the external file containing HSPs from sequence alignments.
Blast High-scoring Segment Pairs over the input sequence are projected over 
the input sequence, taking the best value in every position. Positions without
homology support are assigned the value <tt>NO_SCORE</tt> (parameter file).
By using these homologous regions to the input DNA sequence, exons overlapping 
any HSP will be enhancered and better predictions will be obtained. 

<ul>
<li>HSPs file is in gff format (8 mandatory records plus string group optional).
</li><li> If blastn (DNA vs DNA) is used to obtain the homologous regions, their frame is unknown, so a dot (".") can be used to make three copies from every one.
</li></ul>

<center><font size="2" color="red"> -- It is NOT necessary to provide the 
HSPs records ordered by any position -- </font></center>

</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packHSP* SelectHSP(packExternalInformation* external,
                   char* Locus,
                   long LengthSequence)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Select the group of HSPs to be integrated into the predictions according 
to current Locus name (using a hash table - dictionary of locus). Both FWD and
RVS HSPs will be sorted using a quicksort routine.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long ReadHSP (char* FileName, 
              packExternalInformation* external)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
To place every HSP into the correct array according to their blast frame (1,2,3) and strand. If frame is unknown (blastn), then 3 copies of the same HSP will be produced. (It IS necessary a previous sorting in the HSP file)
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: ReadHSP                                                      *
*                                                                        *
*   Loading High-score Segment Pairs (protein alignment) in GFF format   *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: ReadHSP.c,v 1.6 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* According to Locusname, select a group of HSPs to be sorted */
packHSP* SelectHSP(packExternalInformation* external,
				   char* Locus,
				   long LengthSequence)
{
  int a;
  int frame;
  long i;
  long pos1,pos2;
  packHSP* p;
  
  /* 1. Select the position in the array corresponding to Locus */
  a = getkeyDict(external->locusNames, Locus);
  if (a == NOTFOUND)
	p = NULL;
  else
	{
	  p = external->homology[a];
  
	  /* Recomputing positions in HSPs from reverse strand */
	  /* The visited field prevents from repeating the sorting */
	  if (!p->visited)
		{
		  p->visited = 1;
		  
		  /* 2. Recompute HSPs positions in reverse strand: frames 3, 4 and 5 */
		  for (frame=FRAMES; frame < 2*FRAMES; frame++)
			{
			  /* Calcule new positions */
			  for(i=0; i < p->nSegments[frame]; i++)
				{
				  pos1 = p->sPairs[frame][i]->Pos1;
				  pos2 = p->sPairs[frame][i]->Pos2;
				  
				  p->sPairs[frame][i]->Pos1 =
					LengthSequence - pos2 + 1;
				  
				  p->sPairs[frame][i]->Pos2 =
					LengthSequence - pos1 + 1;
				}
			}

		  /* 3. Quick-Sorting of FWD HSPs and RVS HSPs */
		  SortHSPs(p);
		}
	  
	  /* 4. Reset partial counter of used HSPs */
	  for(i=0; i < STRANDS*FRAMES; i++)
		external->iSegments[i] = 0;
	}

  return(p);
}

/* Input blast HSPs from external file */
long ReadHSP (char* FileName, packExternalInformation* external)
{
  long i,j;
  FILE* file;
  char line[MAXLINE];
  char lineCopy[MAXLINE];
  char *line1;
  char *line2;
  char *line3;
  char *line4;
  char *line5;
  char *line6;
  char *line7;
  char *line8;
  char *line9;

  /* Identifier for a sequence (from dictionary) */
  int a;

  /* If frame = '.' then make three copies of current SR (3 frames) */
  int three;
  char Locusname[LOCUSLENGTH];
  char mess[MAXSTRING];
  long pos1, pos2;
  float score;
  char strand;
  short frame;
  char c;
  
  
  /* Coments: line begins with # */
  /* gff format = Name  Source  Type  Begin  End  Score  Strand  Frame */
  /* group is allowed but skipped */
  
  /* 0. Opening the HSP file */
  if ((file=fopen(FileName, "r"))==NULL)
    printError("The homology file can not be opened to read");
  
  /* 1. Read HSPs */
  i = 0;
  three = 0;
  for(i=0; i<MAXNSEQUENCES; i++)
  
  while(fgets(line,MAXLINE,file)!=NULL)
    {
      /* 2.a. Comment or empty line: forget it */
      if (line[0]=='#' || line[0]=='\n')
		printMess("Skipping comment line in HSPs file");
      else
		{
          /* Backup copy of the line to show error messages */
          strcpy(lineCopy,line);
		  
          /* Extracting GFF features */
          line1 = (char *) strtok(line,"\t");
          line2 = (char *) strtok(NULL,"\t");
          line3 = (char *) strtok(NULL,"\t"); 
          line4 = (char *) strtok(NULL,"\t");
          line5 = (char *) strtok(NULL,"\t");
          line6 = (char *) strtok(NULL,"\t");
          line7 = (char *) strtok(NULL,"\t");
          line8 = (char *) strtok(NULL,"\t");
          line9 = (char *) strtok(NULL,"\n");
		  
		  /* There are 8 mandatory columns and the last one is optional */
		  if (line1 == NULL || line2 == NULL || line3 == NULL ||
			  line4 == NULL || line5 == NULL || line6 == NULL ||
			  line7 == NULL || line8 == NULL)
			{
			  sprintf(mess,"Wrong GFF format in HSPs (number of records):\n-->%s\n",lineCopy);
			  printError(mess);
			}
		  
		  /* 1. Locusname: leave the exon into the correct array */
		  if (sscanf(line1,"%s",Locusname) != 1)
			{
			  sprintf(mess,"Wrong GFF format in HSPs (locusname):\n-->%s\n",lineCopy);
			  printError(mess);
			}
	  
		  /* Look-up the ID for that sequence */
		  a = setkeyDict(external->locusNames,Locusname);
		  if (a >= MAXNSEQUENCES)
			printError("Too many DNA sequences: increase MAXNSEQUENCES parameter");
		  
		  /* 4. Starting position */
		  if (sscanf(line4,"%ld",&pos1) != 1)
			{
			  sprintf(mess,"Wrong GFF format in HSPs (starting position):\n-->%s\n",lineCopy);
			  printError(mess);
			}
		  
		  /* 5. Finishing position */
		  if (sscanf(line5,"%ld",&pos2) != 1)
			{
			  sprintf(mess,"Wrong GFF format in HSPs (finishing position):\n-->%s\n",lineCopy);
			  printError(mess);
			}
		  
		  /* 6. HSP score */
		  if (sscanf(line6,"%f",&score) != 1)
			{
			  sprintf(mess,"Wrong GFF format in HSPs (score):\n-->%s\n",lineCopy);
			  printError(mess);
			}
		  
		  /* 7. Strand (reading sense) [+|-] */
		  if ((sscanf(line7,"%c",&strand)!= 1) ||
			  ((strand != '+') && (strand != '-')))
			{       
			  sprintf(mess,"Wrong GFF format in HSPs (strand):\n-->%s\n",lineCopy);
			  printError(mess);
			}
		  
		  /* 8. Frame = integer or '.' */
		  if (sscanf(line8,"%hd",&frame) != 1)
			{
			  /* Is it a dot? */
			  if ((sscanf(line8,"%c",&c)!= 1) || (c!='.'))
				{
				  sprintf(mess,"Wrong GFF format in HSPs (frame):\n-->%s\n",lineCopy);
				  printError(mess);
				}
			  /* make three copies for this SR */
			  three = 1;
			}
		  else
			{
			  /* Checking input frame between 1..3 */
			  if ((frame < 1) || (frame > 3))
				{
				  sprintf(mess,"Wrong GFF value in HSPs frame (must be in [1..3]):\n-->%s\n",
						  lineCopy);
				  printError(mess);
				}
			}

		  /* Allocating current hsp in packHSP */
		  /* a) Forward sense */
		  if (strand == '+')
			{
			  /* a1. Unknown frame: 3 copies */
			  if (three)
				{
				  /* Replication: 3 SRs for the same coordinates */
				  for (frame=0; frame < FRAMES; frame++)
					{
					  /* New item HSP */
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]
						= (HSP*) RequestNewHSP();
					  
					  /* Setting SR data */
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos1 = pos1;
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos2 = pos2;
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Score = score;
					  external->homology[a]->nSegments[frame]++;
					}
				}
			  /* a2. Known frame */
			  else
				{
				  /* Convert blast frame 3 into frame 0 to store it */
				  frame = (frame % 3);

				  /* New item HSP */
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]
					= (HSP*) RequestNewHSP();
				  
				  /* Setting HSP data */
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos1 = pos1;
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos2 = pos2;
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Score = score;
				  
				  external->homology[a]->nSegments[frame]++;
				}
			} /* end FWD */
		  /* b) Reverse sense */
		  else
			{
			  /* b1. Unknown frame: 3 copies */
			  if (three)
				{
				  /* Replication: 3 HSPs for the same coordinates */
				  /* Frames 3, 4 and 5 as in 0, 1 and 2 (reverse) */
				  for (frame=FRAMES; frame < 2*FRAMES; frame++)
					{
					  /* New item HSP */
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]
						= (HSP*) RequestNewHSP();

					  /* Setting HSP data */
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos1 =
                        pos1;
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos2 =
                        pos2;
					  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Score = 
						score;
					  external->homology[a]->nSegments[frame]++;
					}
				}
			  /* b2. Known frame */
			  else
				{
				  /* Convert blast frame 3 into frame 0 to store it */
				  /* Frames 3, 4 and 5 equal 0, 1 and 2 (reverse) */
				  frame = (frame % 3);
				  frame = FRAMES + frame;

				  /* New item HSP */
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]
					= (HSP*) RequestNewHSP();
				  
				  /* Setting HSP data */
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos1 =
					pos1;
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Pos2 =
					pos2;
				  external->homology[a]->sPairs[frame][external->homology[a]->nSegments[frame]]->Score = 
					score;
				  external->homology[a]->nSegments[frame]++;
				}
			} /* end RVS */
  
		  /* ready for next HSP... */
		  external->homology[a]->nTotalSegments = (three)? 
			external->homology[a]->nTotalSegments + 3: 
			external->homology[a]->nTotalSegments + 1;
		  three = 0;

		  if ((external->homology[a]->nTotalSegments + FRAMES) >= MAXHSP)
			printError("Too many HSPs: increase MAXHSP definition");

		} /* end of if-comment */
    } /* end of while*/

  fclose(file);
  
  /* Obtain the number of different sequences */
  external->nSequences = external->locusNames->nextFree;

  /* Return the number of created HSPs (including replications) */
  for(i=0,j=0; j < external->nSequences; j++) 
	i = i + external->homology[j]->nTotalSegments;


  return(i);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>RecomputePositions.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Position of predicted signals by reading the reverse (negative) sense on
the original input sequence must be translated (normalised) into coordinates in the
forward sense (normal) to be mixed with the forward predictions. Reverse
exons defined with those signals have the strand property "-" (reverse) to
distinguish from forward exons.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void RecomputePositions(packSites* allSites, long l)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Translation from positions (P<sub>-</sub>) in reverse sequence into
positions (P<sub>+</sub>) in forward sequence by computing:<br>
<center><font color="red">
P<sub>+</sub> = L - P<sub>-</sub> - 1<br>
</font></center>
where L is the length of the input sequence.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: RecomputePositions                                           *
*                                                                        *
*   Predicted signals in RVS: translation into FWD sense positions       *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: RecomputePositions.c,v 1.7 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Normalising positions on the reverse (and complemented) sequence */
void RecomputePositions(packSites* allSites, long l)
{
  long i;
  
  for (i=0; i < allSites->nStartCodons; i++)
    (allSites->StartCodons+i)->Position = 
      l-(allSites->StartCodons+i)->Position-1;

  for (i=0; i < allSites->nAcceptorSites; i++)
    (allSites->AcceptorSites+i)->Position = 
      l-(allSites->AcceptorSites+i)->Position-1;

  for (i=0; i < allSites->nDonorSites; i++)
    (allSites->DonorSites+i)->Position = 
      l-(allSites->DonorSites+i)->Position-1;

  for (i=0; i < allSites->nStopCodons; i++)
    (allSites->StopCodons+i)->Position = 
      l-(allSites->StopCodons+i)->Position-1;

  for (i=0; i < allSites->nTS; i++)
    (allSites->TS+i)->Position = 
      l-(allSites->TS+i)->Position-1;

  for (i=0; i < allSites->nTE; i++)
    (allSites->TE+i)->Position = 
      l-(allSites->TE+i)->Position-1;
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>RequestMemory.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
This set of functions are the responsible of memory management, allocating
main geneid data structures, from predictions to parameters and statistical
models, as well as temporary structures reset in every fragment of the
input sequence.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>account* RequestMemoryAccounting()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for account data structure.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>char* RequestMemorySequence(long L)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for a DNA sequence.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packSites* RequestMemorySites()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for main structure pack of sites (forward or reverse sense)
and every type of signal: acceptor and donor splice sites, start and
stop in translation.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packExons* RequestMemoryExons()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for pack of exons and every type of exons:
NUMEXONS is modified (divided) by RSINGL, RFIRST, RINTER, RTERMI and RORF
ratios because some type of exons (internal and terminal) appear more
frequently than others.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>exonGFF* RequestMemorySortExons()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory to sort exons found in the current fragment.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packEvidence* RequestMemoryEvidence()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for input annotations (evidences).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packHSP* RequestMemoryHomology()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for input similarity to protein regions (homology).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packExternalInformation* RequestMemoryExternalInformation()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for external information (dictionary of Locus names)
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packGC* RequestMemoryGC()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for the precomputed array of G/C's and N's nucleotides on a
DNA subsequence.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>gparam* RequestMemoryParams()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for the statistical model of one isochore loading from
the parameter file: profiles, Markov initial/transition arrays, exon scoring
parameters. Memory for temporary arrays which compute accumulated sum of
penta/hexanucleotides in every split.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>gparam ** RequestMemoryIsochoresParams()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for the array of isochores and their common information:
gene model dictionary and allowed distances arrays.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void RequestMemoryProfile(profile* p)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for every position containing a Markov chain inside in a Position
Weight Array (profile).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packGenes* RequestMemoryGenes()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for the main structure, Ghost exon, best partial genes (Ga) and
sorting by donor functions (d-array) in every gene class, necessary in
genamic.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>packDump* RequestMemoryDumpster()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for backup information between two fragments: sites, exons
and a hash table useful to save only once every exon and avoid
usual redundancy between best partial genes (they share most exons).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>dict* RequestMemoryAaDictionary()
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Memory for the genetic code, a hash table to translate from predicted genes
or exons into proteins.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: RequestMemory                                                *
*                                                                        *
*   Asking operating system for memory for geneid data structures        *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: RequestMemory.c,v 1.19 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Predicted amount of sites and exons found in one split */
extern long NUMSITES, NUMU12SITES, NUMU12EXONS, NUMU12U12EXONS, NUMEXONS, MAXBACKUPSITES, MAXBACKUPEXONS;
extern int scanORF;
extern int SRP,EVD,UTR,GENEID, U12GTAG, U12ATAC;
extern short SPLICECLASSES;

/* Allocating accounting data structure in memory */
account* RequestMemoryAccounting()
{
  account* m; 

  if ((m = (account *) malloc(sizeof(account))) == NULL)
	printError("Not enough memory: account");

  return(m);
}

/* Allocating input sequence in memory */
char* RequestMemorySequence(long L)
{
  char* s;

  if ((s = (char*) calloc(L,sizeof(char))) == NULL)
    printError("Not enough memory: DNA input sequence"); 

  return(s);
}

/* Allocating pack of sites (only in one sense) in memory */
packSites* RequestMemorySites()
{
  packSites* allSites;

  /* Allocating memory for sites */
  if ((allSites = 
       (struct s_packSites *) malloc(sizeof(struct s_packSites))) == NULL)
    printError("Not enough memory: pack of sites");  
  
  /* Start codons */
  if ((allSites->StartCodons = 
       (struct s_site *) calloc(NUMSITES, sizeof(struct s_site))) == NULL)
    printError("Not enough memory: start codons");
  
  /* Acceptor sites */
  if ((allSites->AcceptorSites = 
       (struct s_site *) calloc(NUMSITES, sizeof(struct s_site))) == NULL)
    printError("Not enough memory: acceptor sites");
	      	      
  /* Donor sites */
  if ((allSites->DonorSites = 
       (struct s_site *) calloc(NUMSITES, sizeof(struct s_site))) == NULL)
    printError("Not enough memory: donor sites");

  /* Stop codons */
  if ((allSites->StopCodons = 
       (struct s_site *) calloc(NUMSITES, sizeof(struct s_site))) == NULL)
    printError("Not enough memory: stop codons");

  if (UTR){
    /* TSS */
    if ((allSites->TS = 
	 (struct s_site *) calloc(NUMSITES, sizeof(struct s_site))) == NULL)
      printError("Not enough memory: TSS");
    
    /* TES */
    if ((allSites->TE = 
	 (struct s_site *) calloc(NUMSITES, sizeof(struct s_site))) == NULL)
      printError("Not enough memory: TES");
  }
  return(allSites);
}

/* Allocating pack of exons (only in one sense) in memory */
packExons* RequestMemoryExons()
{
  packExons* allExons;
  long HowMany;
  
  /* Allocating memory for exons */
  if ((allExons = 
       (struct s_packExons *) malloc(sizeof(struct s_packExons))) == NULL)
    printError("Not enough memory: pack of exons");  

  /* InitialExons */
  HowMany = (long)(NUMEXONS/RFIRST);
  if ((allExons->InitialExons = 
       (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
    printError("Not enough memory: first exons");
      
  /* InternalExons */
  HowMany = (long)(NUMEXONS/RINTER); 
  if ((allExons->InternalExons = 
       (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
    printError("Not enough memory: internal exons");

  /* ZeroLengthExons */
  HowMany = (long)(NUMEXONS/RINTER); 
  if ((allExons->ZeroLengthExons = 
       (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
    printError("Not enough memory: zero length exons");
         
  /* TerminalExons */
  HowMany = (long)(NUMEXONS/RTERMI);
  if ((allExons->TerminalExons = 
       (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
    printError("Not enough memory: terminal exons");

  /* SingleExons */
  HowMany = (long)(NUMEXONS/RSINGL);
  if ((allExons->Singles = 
       (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
    printError("Not enough memory: single genes");
  
  if (UTR){
    /* UTR Exons */
    HowMany = (long)(NUMEXONS/RUTR);
    if ((allExons->UtrInitialExons = 
	 (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
      printError("Not enough memory: UtrInitialExons");

    HowMany = (long)(NUMEXONS/RUTR);
    if ((allExons->UtrInitialHalfExons = 
	 (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
      printError("Not enough memory: UtrInitialhalfExons");

    HowMany = (long)(NUMEXONS/RUTR);
    if ((allExons->UtrInternalExons = 
	 (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
      printError("Not enough memory: UtrInternalExons");

    HowMany = (long)(NUMEXONS/RUTR);
    if ((allExons->Utr5InternalHalfExons = 
	 (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
      printError("Not enough memory: Utr5InternalHalfExons");

    HowMany = (long)(NUMEXONS/RUTR);
    if ((allExons->Utr3InternalHalfExons = 
	 (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
      printError("Not enough memory: Utr3InternalHalfExons");

    HowMany = (long)(NUMEXONS/RUTR);
    if ((allExons->UtrTerminalHalfExons = 
	 (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
      printError("Not enough memory: UtrTerminalHalfExons");

    HowMany = (long)(NUMEXONS/RUTR);
    if ((allExons->UtrTerminalExons = 
	 (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
      printError("Not enough memory: UtrTerminalExons");
  }
 

  /* IF Scan ORF is switched on... */
  if (scanORF)
    {
	  HowMany = (long)(NUMEXONS/RORF);
	  if ((allExons->ORFs = 
		   (exonGFF*) calloc(HowMany, sizeof(exonGFF))) == NULL)
        printError("Not enough memory: Open Reading Frames");
    }
  allExons->nInitialExons = 0;
  allExons->nInternalExons = 0;
  allExons->nZeroLengthExons = 0;
  allExons->nTerminalExons = 0;
  allExons->nSingles = 0;
  allExons->nORFs = 0;
  allExons->nUtrInitialExons = 0;
  allExons->nUtrInitialHalfExons = 0;
  allExons->nUtrInternalExons = 0;
  allExons->nUtr5InternalHalfExons = 0;
  allExons->nUtr3InternalHalfExons = 0;
  allExons->nUtrTerminalHalfExons = 0;
  allExons->nUtrTerminalExons = 0;

  return(allExons);
}

/* Allocating memory for sorting the set of predicted exons */
exonGFF* RequestMemorySortExons()
{
  exonGFF *exons;
  long HowMany;

  /* Sorting Exons */
  HowMany = NUMEXONS * FSORT;
  if ((exons =
       (exonGFF*) calloc(HowMany, sizeof(exonGFF)))  == NULL)
    printError("Not enough memory: table to sort exons");

  return(exons);
}

/* Allocating memory for sorting the set of predicted sites */
site* RequestMemorySortSites()
{
  site *sites;
  long HowMany;

  /* Sorting Exons */
  HowMany = NUMSITES * FSORT;
  if ((sites =
       (site*) calloc(HowMany, sizeof(site)))  == NULL)
    printError("Not enough memory: table to sort sites");

  return(sites);
}

/* Allocating memory for input evidences (annotations) */
packEvidence* RequestMemoryEvidence()
{
  packEvidence* p;

  /* Allocating memory for structure */
  if ((p = 
       (struct s_packEvidence *) malloc(sizeof(struct s_packEvidence))) == NULL)
    printError("Not enough memory: pack of evidences");    

  /* Evidences sites */
  if ((p->vSites = 
       (struct s_site *) calloc(3*MAXEVIDENCES, sizeof(struct s_site))) == NULL)
    printError("Not enough memory: evidences sites");

  /* Evidences exons (records) */
  if ((p->vExons =
       (exonGFF*) calloc(MAXEVIDENCES, sizeof(exonGFF)))  == NULL)
    printError("Not enough memory: evidences exons");

  /* Set counters */
  p->nvSites = 0;
  p->nvExons = 0;

  return(p);
}

HSP* RequestNewHSP()
{
  HSP* p;

  /* New HSP */
  if ((p = (HSP *) malloc(sizeof(HSP))) == NULL)
    printError("Not enough space to hold one new HSP");

  return(p);
}


/* Allocating memory for blast HSPs (homology information) */
packHSP* RequestMemoryHomology()
{
  packHSP* p;
  int i;
  long HowMany;

  /* TWO senses plus THREE reading frames */
  HowMany = STRANDS*FRAMES;

  /* Allocating memory for similarity regions structure */
  if ((p = 
       (struct s_packHSP *) malloc(sizeof(struct s_packHSP))) == NULL)
    printError("Not enough memory: pack of homology information");    

  /* For each (strand,frame) a list of HSPs will be used */
  if ((p->sPairs = 
       (HSP ***) calloc(HowMany, sizeof(HSP**))) == NULL)
    printError("Not enough memory: general array of HSPs");

  for(i=0; i<HowMany; i++)
    if ((p->sPairs[i] = 
		 (HSP **) calloc(MAXHSP, sizeof(HSP*))) == NULL)
      printError("Not enough space: individual array of pointers to HSP");  
  
  /* Counters */
  if ((p->nSegments =
       (long*) calloc(HowMany, sizeof(long)))  == NULL)
    printError("Not enough memory: HSP global counter (frame/strand)");

  /* Set counters */
  for(i=0;i<HowMany;i++)
	p->nSegments[i] = 0;
      
  p->nTotalSegments = 0;
  p->visited = 0;

  return(p);
}

/* Alocating memory for external information */
packExternalInformation* RequestMemoryExternalInformation()
{
  packExternalInformation* p;
  int i;
  long HowMany;

  /* TWO senses plus THREE reading frames */
  HowMany = STRANDS*FRAMES;

  /* 0. Allocating main structure */
  /* Allocating memory for similarity regions structure */
  if ((p = 
       (struct s_packExternalInformation *) 
	   malloc(sizeof(struct s_packExternalInformation))) == NULL)
    printError("Not enough memory: pack of external information");  

  /* 1. Dictionary of exon features */
  if ((p->locusNames = (dict *)malloc(sizeof(dict))) == NULL)
    printError("Not enough memory: dictionary of locus names");

  resetDict(p->locusNames);

  /* 2. Arrays of evidence and homology records */
  if (EVD || !GENEID)
	{
	  if ((p->evidence =
		   (packEvidence**) calloc(MAXNSEQUENCES, sizeof(packEvidence*)))  == NULL)
		printError("Not enough memory: array of evidence information");
	  
	  for(i=0; i<MAXNSEQUENCES; i++)
		  p->evidence[i] = (packEvidence*) RequestMemoryEvidence();
	}

  if (SRP)
	{
	  if ((p->homology =
		   (packHSP**) calloc(MAXNSEQUENCES, sizeof(packHSP*)))  == NULL)
		printError("Not enough memory: array of homology information");
	  
	  for(i=0; i<MAXNSEQUENCES; i++)
		p->homology[i] = (packHSP*) RequestMemoryHomology();
	}
  
  /* 3. Counters for every sequence: evidence */
  if (EVD)
	{
	  p->i1vExons = 0;
	  p->i2vExons = 0;
	  p->ivExons = 0;
	}

  /* 4. Counters for every sequence: homology */
  if (SRP)
	{
	  if ((p->iSegments =
		   (long*) calloc(HowMany, sizeof(long)))  == NULL)
		printError("Not enough memory: HSP partial counter (frame/strand)");
	  
	  /* Set counters */
	  for(i=0;i<HowMany;i++)
		p->iSegments[i] = 0;
	  
	  /* Pre-processing array */
	  if ((p->sr = 
		   (float **) calloc(HowMany, sizeof(float*))) == NULL)
		printError("Not enough memory: general preprocessing array of HSPs");
	  
	  for(i=0; i<HowMany; i++)
		if ((p->sr[i] = 
			 (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
		  printError("Not enough space: individual preprocessing array of HSPs"); 
	  if (UTR)
	    {
	      /* Pre-processing array (accurate read counts)*/
	      if ((p->readcount = 
		   (float **) calloc(HowMany, sizeof(float*))) == NULL)
		printError("Not enough memory: general preprocessing array of read counts");
	  
	      for(i=0; i<HowMany; i++)
		if ((p->readcount[i] = 
		     (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
		  printError("Not enough space: individual preprocessing array of read counts");
	    }
	}

  return(p);
}


/* Allocating memory for GCinfo */
packGC* RequestMemoryGC()
{
  packGC*  p;

  /* Allocating memory for GC structure */
  if ((p = 
       (struct s_packGC *) malloc(sizeof(struct s_packGC))) == NULL)
    printError("Not enough memory: GC information");    

  /* GC content array */
  if ((p->GC = (long *) calloc(LENGTHSi, sizeof(long))) == NULL)
    printError("Not enough memory: packGC (GC array)");

  /* N's content array */
  if ((p->N = (long *) calloc(LENGTHSi, sizeof(long))) == NULL)
    printError("Not enough memory: packGC (N array)");

  return (p);
}

/* Allocating memory for statistical model parameters of one isochore */
gparam* RequestMemoryParams()
{
  gparam* gp;
  long OligoDim;

  /* 0. Main structure: gparam */
  if ((gp = (gparam*) malloc(sizeof(gparam)))  == NULL)
    printError("Not enough memory: isochore model");

  /* 1. Profiles for signals */
  if ((gp->PolyASignalProfile = (profile *) malloc(sizeof(profile))) == NULL)  
    printError("Not enough memory: polyA profile");

  if ((gp->StartProfile = (profile *) malloc(sizeof(profile))) == NULL)  
    printError("Not enough memory: start profile");

  if ((gp->AcceptorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: acceptor profile");

  if ((gp->U12gtagAcceptorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: u12gtag acceptor profile");

  if ((gp->U12atacAcceptorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: u12atac acceptor profile");

  if ((gp->PolyPTractProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: acceptor Poly Pyrimidine Tract profile");

  if ((gp->BranchPointProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: acceptor Branch Point profile");

  if ((gp->U12BranchPointProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: u12 acceptor Branch Point profile");
	
  if ((gp->DonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U2 donor profile");

  if ((gp->U2gcagDonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U2 GCAG donor profile");
	
  if ((gp->U2gcagDonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U2 GCAG donor profile");
	
  if ((gp->U2gtaDonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U2 GTA donor profile");
	
  if ((gp->U2gtgDonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U2 GTG donor profile");
	
  if ((gp->U2gtyDonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U2 GTY donor profile");

  if ((gp->U12gtagDonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U12 GTAG donor profile");

  if ((gp->U12atacDonorProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: U12 ATAC donor profile");

  if ((gp->StopProfile = (profile *) malloc(sizeof(profile))) == NULL)
    printError("Not enough memory: stop profile");

  /* 2. Markov model: initial and transition values */
  OligoDim = (int)pow((float)4,(float)OLIGOLENGTH);
  
  if ((gp->OligoLogsIni[0]=(float *) calloc(OligoDim, sizeof(float))) == NULL)
    printError("Not enough memory: Markov initial pentanucleotides (0)");

  if ((gp->OligoLogsIni[1]=(float *) calloc(OligoDim, sizeof(float))) == NULL)
    printError("Not enough memory: Markov initial pentanucleotides (1)");

  if ((gp->OligoLogsIni[2]=(float *) calloc(OligoDim, sizeof(float))) == NULL)
    printError("Not enough memory: Markov initial pentanucleotides (2)");

  if ((gp->OligoLogsTran[0]=(float *) calloc(OligoDim, sizeof(float))) == NULL)
    printError("Not enough memory: Markov chains - hexanucleotides (0)");

  if ((gp->OligoLogsTran[1]=(float *) calloc(OligoDim, sizeof(float))) == NULL)
    printError("Not enough memory: Markov chains - hexanucleotides (1)");

  if ((gp->OligoLogsTran[2]=(float *) calloc(OligoDim, sizeof(float))) == NULL)
    printError("Not enough memory: Markov chains - hexanucleotides (2)"); 

  /* 3. Markov temporary data structures to compute every split: LENGTHSi */
  if ((gp->OligoDistIni[0] = 
       (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
    printError("Not enough memory: temp. initial pentanucleotides sum (0)");
  
  if ((gp->OligoDistIni[1] = 
       (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
    printError("Not enough memory: temp. initial pentanucleotides sum (1)");
  
  if ((gp->OligoDistIni[2] = 
       (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
    printError("Not enough memory: temp. initial pentanucleotides sum (2)");
  
  if ((gp->OligoDistTran[0] = 
       (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
    printError("Not enough memory: temp. Markov hexanucleotides sum (0)");    
  
  if ((gp->OligoDistTran[1] = 
       (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
    printError("Not enough memory: temp. Markov hexanucleotides sum (1)");    
  
  if ((gp->OligoDistTran[2] = 
       (float *) calloc(LENGTHSi, sizeof(float))) == NULL)
    printError("Not enough memory: temp. Markov hexanucleotides sum (2)");    

  /* 4. Exons score parameters */
  if ((gp->Initial = (paramexons *)malloc(sizeof(paramexons))) == NULL)  
    printError("Not enough memory: exons scoring parameters (first)");

  if ((gp->Internal = (paramexons *)malloc(sizeof(paramexons))) == NULL)  
    printError("Not enough memory: exons scoring parameters (internal)");
 
  if ((gp->Terminal = (paramexons *)malloc(sizeof(paramexons))) == NULL)  
    printError("Not enough memory: exons scoring parameters (terminal)");

  if ((gp->Single = (paramexons *)malloc(sizeof(paramexons))) == NULL)  
    printError("Not enough memory: exons scoring parameters (single)");
  
  if ((gp->utr = (paramexons *)malloc(sizeof(paramexons))) == NULL)  
    printError("Not enough memory: exons scoring parameters (utr)");

  return(gp);
}

/* Allocating memory (all of the isochores) */
gparam ** RequestMemoryIsochoresParams()
{
  gparam** isochores;
  int i;

  /* Allocating the array of isochores */
  if ((isochores = (gparam **) calloc(MAXISOCHORES, sizeof(gparam *))) == NULL)
    printError("Not enough memory: isochores array");

  /* Allocating every separate isochore */
  for(i=0; i<MAXISOCHORES; i++)
    isochores[i] = (gparam *) RequestMemoryParams();
  
  /* Allocating space for global parameters (gene model) */
  if ((isochores[0]->D = (dict *)malloc(sizeof(dict))) == NULL)
    printError("Not enough memory: dictionary of exon types");

  if ((isochores[0]->nc = (int *) calloc(MAXENTRY, sizeof(int))) == NULL)
    printError("Not enough memory: nc-array (gene model)");

  if ((isochores[0]->ne = (int *) calloc(MAXENTRY, sizeof(int))) == NULL)
    printError("Not enough memory: ne-array (gene model)");

  if ((isochores[0]->md = (long *) calloc(MAXENTRY, sizeof(long))) == NULL)
    printError("Not enough memory: minDist (gene model)");

  if ((isochores[0]->Md = (long *) calloc(MAXENTRY, sizeof(long))) == NULL)
    printError("Not enough memory: maxDist (gene model)");

  return(isochores);
}

/* Allocating memory for Markov chain in every position of the profile */
/* This function is called from readparams.c when dimension is known */
void RequestMemoryProfile(profile* p)
{
  int i;
  
  /* Transition probabilities in every position of the PWA */
  p->dimensionTrans = (int)pow((float)5,(float)(p->order+1));   

  for(i=0; i < p->dimension; i++)
    if ((p->transitionValues[i] = 
		 (float *) calloc(p->dimensionTrans, sizeof(float))) == NULL)
      printError("Not enough memory: signal profile transition values");
}

/* Allocating memory for the best set of predicted genes and extra info */
packGenes* RequestMemoryGenes()
{
  packGenes* pg;
  int aux, aux2, aux3;

  /* 0. Allocating memory for pack of genes (main structure) */
  if ((pg = 
       (struct s_packGenes *) malloc(sizeof(struct s_packGenes))) == NULL)
    printError("Not enough memory: pack of genes");  

  /* 1. Allocating memory space for Ghost Exon */
  if (( pg->Ghost = (exonGFF *) malloc(sizeof(exonGFF))) == NULL)
    printError("Not enough memory: Ghost Exon");

  if ((pg->Ghost->Acceptor = (site *) malloc(sizeof(site))) == NULL)
    printError("Not enough memory: Ghost Exon acceptor");

  if ((pg->Ghost->Donor = (site *) malloc(sizeof(site))) == NULL)
    printError("Not enough memory: Ghost Exon donor");

  /* Mark this exon as Ghost Exon */
  pg->Ghost->Strand = '*';
  pg->Ghost->Remainder = 0;
  pg->Ghost->Frame = 0;
  pg->Ghost->GeneScore = 0.0;
  pg->Ghost->Donor->Score = 0;
  pg->Ghost->Donor->Position = 0;
  pg->Ghost->Donor->class = U2;
  pg->Ghost->Acceptor->Score = 0;
  pg->Ghost->Acceptor->Position = 0;
  pg->Ghost->Acceptor->class = U2;
  strcpy(pg->Ghost->Donor->type,sU2type);
  strcpy(pg->Ghost->Donor->subtype,sU2);
  strcpy(pg->Ghost->Acceptor->type,sU2type);
  strcpy(pg->Ghost->Acceptor->subtype,sU2);
  pg->Ghost->offset1 = 0;
  pg->Ghost->offset2 = 0;
  pg->GOptim = pg->Ghost;
  
  /* 2. Allocating memory space for Ga */
  /* Ga is the array of best predicted genes (in every gene class) */ 
  if ((pg->Ga = (exonGFF* ***)calloc(MAXENTRY, sizeof(exonGFF* **))) == NULL)
    printError("Not enough memory: Ga array of genes");

  /* Initialize Ga-exons: everybody looking at the Ghost exon */
  /* MAXENTRY represents the maximum number of gene classes */
  for(aux=0; aux<MAXENTRY; aux++)
    {
      if ((pg->Ga[aux] = (exonGFF* **)calloc(FRAMES, sizeof(exonGFF* *))) == NULL)
        printError("Not enough memory: 6 frames in Ga array of genes");

      for(aux2=0; aux2 < FRAMES; aux2++){
      if ((pg->Ga[aux][aux2] = (exonGFF* *)calloc(SPLICECLASSES, sizeof(exonGFF*))) == NULL)
        printError("Not enough memory: 3 splice classes in Ga array of genes");

	for(aux3=0; aux3 < SPLICECLASSES; aux3++){
	  pg->Ga[aux][aux2][aux3] = pg->Ghost;
	}
      }
      	
    }

  /* 3. Allocate memory space for the set of auxiliary arrays */
  /* Memory for the array of sorting by donor functions (one per class) */
  if ((pg->d = (exonGFF* **)calloc(MAXENTRY, sizeof(exonGFF* *))) == NULL)
    printError("Not enough memory: set of d-arrays (sort by donor)");
  
  /* Memory for every sorting function (alone) */
  for(aux=0; aux < MAXENTRY; aux++) 
    if ((pg->d[aux] = (exonGFF* *)calloc(FDARRAY * NUMEXONS, sizeof(exonGFF*))) == NULL)
      printError("Not enough memory: sort-by-donor functions");
  
  if ((pg->km = (long *)calloc(MAXENTRY, sizeof(long))) == NULL)
    printError("Not enough memory: total counters of sort-by-donor functions");

  if ((pg->je = (long *)calloc(MAXENTRY, sizeof(long))) == NULL)
    printError("Not enough memory: partial counters of sort-by-donor functions");

  return(pg);
}

/* Allocating memory for temporary but necessary backup information */
/* This information is required to continue the process between 2 splits */
packDump* RequestMemoryDumpster()
{
  packDump* d;
  long HowMany;

  /* 0. Allocating memory for dumpster */
  if ((d = 
       (struct s_packDump *) malloc(sizeof(struct s_packDump))) == NULL)
    printError("Not enough memory: dumpster");  

  /* 1. Temporary dumpster Sites */
  if ((d->dumpSites = 
       (struct s_site *) calloc(MAXBACKUPSITES, sizeof(struct s_site))) == NULL)
    printError("Not enough memory: backup sites");

  /* 2. Temporary dumpster exons */
  if ((d->dumpExons = 
       (exonGFF*) calloc(MAXBACKUPEXONS, sizeof(struct s_exonGFF))) == NULL)
    printError("Not enough memory: backup exons");  

  /* 3. Dumpster hash to find backup exons quickly */
  if ((d->h = 
       (dumpHash*) malloc(sizeof(struct s_dumpHash))) == NULL)
    printError("Not enough memory: dumpster hash table structure");  
  
  HowMany = (long) (MAXBACKUPEXONS / HASHFACTOR);

  if ((d->h->T =
       (dumpNode**) calloc(HowMany, sizeof(dumpNode*))) == NULL)
    printError("Not enough memory: dumpster hash table");   

  /* 4. Set counters */
  d->ndumpSites = 0;
  d->ndumpExons = 0;
  resetDumpHash(d->h);
  
  return(d);
}

/* Allocate the genetic code to translate from genes into proteins */
dict* RequestMemoryAaDictionary()
{
  dict* dAA;

  /* 1. Allocating memory for aminoacid dictionary */
  if ((dAA = (dict *)malloc(sizeof(dict))) == NULL)
    printError("Not enough memory: aa-dictionary");

  /* 2. Reset dictionary */
  resetDict(dAA);

  /* 3. Filling it in: amino acids and codons */
  setAADict(dAA,"GCA",'A');
  setAADict(dAA,"GCC",'A');
  setAADict(dAA,"GCG",'A');
  setAADict(dAA,"GCT",'A');
  setAADict(dAA,"TGC",'C');
  setAADict(dAA,"TGT",'C');
  setAADict(dAA,"GAC",'D');
  setAADict(dAA,"GAT",'D');
  setAADict(dAA,"GAA",'E');
  setAADict(dAA,"GAG",'E');
  setAADict(dAA,"TTC",'F');
  setAADict(dAA,"TTT",'F');
  setAADict(dAA,"GGA",'G');
  setAADict(dAA,"GGC",'G');
  setAADict(dAA,"GGG",'G');
  setAADict(dAA,"GGT",'G');
  setAADict(dAA,"CAC",'H');
  setAADict(dAA,"CAT",'H');
  setAADict(dAA,"ATA",'I');
  setAADict(dAA,"ATC",'I');
  setAADict(dAA,"ATT",'I');
  setAADict(dAA,"AAA",'K');
  setAADict(dAA,"AAG",'K');
  setAADict(dAA,"TTA",'L');
  setAADict(dAA,"TTG",'L');
  setAADict(dAA,"CTA",'L');
  setAADict(dAA,"CTC",'L');
  setAADict(dAA,"CTG",'L');
  setAADict(dAA,"CTT",'L');
  setAADict(dAA,"ATG",'M');
  setAADict(dAA,"AAC",'N');
  setAADict(dAA,"AAT",'N');
  setAADict(dAA,"CCA",'P');
  setAADict(dAA,"CCC",'P');
  setAADict(dAA,"CCG",'P');
  setAADict(dAA,"CCT",'P');
  setAADict(dAA,"CAA",'Q');
  setAADict(dAA,"CAG",'Q');
  setAADict(dAA,"AGA",'R');
  setAADict(dAA,"AGG",'R');
  setAADict(dAA,"CGA",'R');
  setAADict(dAA,"CGC",'R');
  setAADict(dAA,"CGG",'R');
  setAADict(dAA,"CGT",'R');
  setAADict(dAA,"AGC",'S');
  setAADict(dAA,"AGT",'S');
  setAADict(dAA,"TCA",'S');
  setAADict(dAA,"TCC",'S');
  setAADict(dAA,"TCG",'S');
  setAADict(dAA,"TCT",'S');
  setAADict(dAA,"ACA",'T');
  setAADict(dAA,"ACC",'T');
  setAADict(dAA,"ACG",'T');
  setAADict(dAA,"ACT",'T');
  setAADict(dAA,"GTA",'V');
  setAADict(dAA,"GTC",'V');
  setAADict(dAA,"GTG",'V');
  setAADict(dAA,"GTT",'V');
  setAADict(dAA,"TGG",'W');
  setAADict(dAA,"TAC",'Y');
  setAADict(dAA,"TAT",'Y');
  setAADict(dAA,"TAA",'*');
  setAADict(dAA,"TAG",'*');
  setAADict(dAA,"TGA",'*');

  return(dAA);
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>ScoreExons.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
This module is implemented to score (to give a measure of reliability) and
filter predicted exons. There are 3 different scoring sources which make
up the final value for a given exon: score from signals (sites), score from
protein coding potential probability and score from provided homology
information. Statistical parameters for every type of exon are extracted
from parameters file. For protein coding potential, a Markov model of order
5 is employed, supporting different isochores usage for predictions on
different G+C content sequences. G+C frequencies and Markov transition
scores are computed by using the accumulated sum technique, with a linear
cost instead of the usual quadratic value.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>int SelectIsochore(float percent, gparam** isochores)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Given a float value (between 0 and 1) representing the G+C value in a DNA
region, returns the identifier of the isochore whose coding potential
Markov model is adapted to work under this range. Isochores are not supposed
to be sorted and range is not verified anywhere so it is strongly recommended
to be careful when parameter file is modified.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>float ComputeGC(packGC* GCInfo, long inigc, long endgc)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
G+C content (percentage): computing step. For every region, subsequence of
the original sequence or fragment, the percent of G+C is quickly computed
by using the accumulated sum technique: instead of scanning the sequence
whenever is necessary to count the G+C percentage in a subsequence of the
original input (i.e. exons), it is much more efficient to write down the frequency
of a given nucleotide until every position, and then, the absolute frequency 
for that nucleotide between 2 positions is the rest of both accumulated
values (Linear time versus quadratic cost). Unknown nucleotides (N) are not
taken into account because sequences sometimes might contain an important
amount of them.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void CGScan(char* s, packGC* GCInfo, long l1, long l2)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
G+C content (percentage): pre-processing step. Scan the whole sequence, counting
how many C/Gs or Ns are in. Then, resting the accumulated values stored
in any two positions (i.e. start and end of a subsequence) divided by the
rest of these values (i.e. length of the subsequence) is the G+C content
of the corresponding subsequence of the original input, between those
two positions.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long OligoToInt(char* s, int ls)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Translation from a string into a numerical value according to the
function f such that f(A) = 0, f(C) = 1, f(G) = 2, f(T) = 3, and f(N) = 4.
It is used to index arrays using olinucleotides by translating them into
integers.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void MarkovScan(char* sequence,
                gparam* gp,
                float* OligoDistIni[3], 
                float* OligoDistTran[3],
                long l1, long l2) 
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Score exons: pre-processing step. Exons are scored by using a Markov model:
initial matrix and transition matrices. Score of a given exon is: score 
assigned for the first pentanucleotide (initial value) plus score computed
for the hexanucleotides content derived from codon bias (transition values).
To compute the transtion value, the accumulated values of scores for every
possible (3) subsequence into the original input are computed. Then, to score
an exon, the rest between the accumulated values for its 2 ends or delimiting
positions must be computed. In this way, scoring one exon is executed with
a constant cost instead of scanning the whole exon (linear), for every exon
(linear time versus quadratic).
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void HSPScan(packExternalInformation* external,
             packHSP* hsp, 
             int Strand, 
             long l1, long l2)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
[Optional]. If homology information about the input sequence is provided,
projection of HSPs overlapping current fragment of DNA is performed into
an array of l2 - l1 +1 positions.
</font>

</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void HSPScan2(packExternalInformation* external,
              packHSP* hsp, 
              int Strand, 
              long l1, long l2)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
[Optional]. If homology information about the input sequence is provided,
the array containing HSP projection is preprocessed to save precomputed
sums of every subset of positions in the current sequence fragment.
</font>

</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>float ScoreHSPexon(exonGFF* exon, 
                   int Strand, 
                   packExternalInformation* external, 
                   long l1, long l2)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
[Optional]. If homology information about the input sequence is provided,
exons supported (total or partial intersection) by homology regions increase their
score proportionally. HSPs are similarity to protein regions (projections
over the sequence of blast High-scoring Segment Pairs in which, the
best score for every position is recorded). <font color="red">.
</font>
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>long Score(exonGFF *Exons,
           long nExons,
           long l1,
           long l2,
           int Strand,
           packExternalInformation* external,
           packHSP* hsp,
           gparam** isochores,
           packGC* GCInfo)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Score exons: computing step. For every exon from the input, computing the
coding potential score (Markov chain) by using a specific isochore
according to its G+C content. Homology to protein score is computed from
a provided list of HSPs. The final exon score result of a weighted
combination (site, exon and homology factors) between coding potential 
score and score from both signals, plus homology score. There are 
cutoff points for the coding potential and final scores. It returns 
the number of exons overcoming the filter.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void ScoreExons(char *Sequence, 
                packExons* allExons, 
                long l1,
                long l2,
                int Strand,
                packExternalInformation* external,
                packHSP* hsp,
                gparam** isochores,
                int nIsochores,
                packGC* GCInfo)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Main exon scoring routine. control the data flow.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: ScoreExons                                                   *
*                                                                        *
*   Score(exon) = reliability measure about coding potential regions     *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                *
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

#include "geneid.h"

extern float MRM;
extern int UTR;
extern int scanORF;
extern float EW;
extern float U12EW;
extern int SRP;
extern float NO_SCORE;
extern int U12GTAG;
extern int U12ATAC;
extern float RSSMARKOVSCORE;
extern int RSS;
extern int BKGD_SUBTRACT_FLANK_LENGTH;

/* Matrix to translate characters to numbers. borrowed from jwf */
int TRANS[] = {
  /* Control characters */    
  4,4,4,4,4,4,4,4,
  4,4,4,4,4,4,4,4,
  4,4,4,4,4,4,4,4,
  4,4,4,4,4,4,4,4,
  /* Punctuation and digits */
  4,4,4,4,4,4,4,4,
  4,4,4,4,4,4,4,4,
  4,4,4,4,4,4,4,4,
  4,4,4,4,4,4,4,4,
  /* Capitals */     /*  A=0; C=1; G=2; T=3; other = 4  */
  4,0,4,1,4,4,4,2,   /* @,A-G: A,C and G found */
  4,4,4,4,4,4,4,4,   /* H-O   */
  4,4,4,4,3,3,4,4,   /* P-W: T and U found */
  4,4,4,4,4,4,4,4,   /* X-Z,etc */
  /* Lower case */
  4,0,4,1,4,4,4,2,   /*  @,A-G  */
  4,4,4,4,4,4,4,4,   /*   H-O   */
  4,4,4,4,3,3,4,4,   /*   P-W   */
  4,4,4,4,4,4,4,4    /* X-Z,etc */
};

/* Translation from string into integer: for oligonucleotides with this length */
/* s: sequence; ls: length of sequence; cardinal: length of the alphabet */
long OligoToInt(char* s, int ls, int cardinal)
{ 
  long index;
  int weight;
  short i;
  
  index = 0;
  weight = 1;
  
  for ( i=ls-1; i>=0; --i )
    {
      index += weight*TRANS[(int)s[i]];
      weight *= cardinal;
    }
  return(index);
}


/* Select the isochore trained to work with this G+C content */
int SelectIsochore(float percent, gparam** isochores)
{
  int i;
  int stop;

  /* Translation from 0.xy to XY */
  percent = PERCENT * percent;

  /* Isochore key */
  i = 0;

  /* Value is between the current isochore range? */
  stop = (percent >= isochores[i]->leftValue &&
	      percent <= isochores[i]->rightValue);

  while(!stop)
    {
      i++;

      /* Value is between the current isochore range? */
      stop = (percent >= isochores[i]->leftValue &&
			  percent <= isochores[i]->rightValue);
    }

  return(i);
}

/* Compute the percentage of G+C nucleotides on a DNA sequence */
float ComputeGC(packGC* GCInfo, long inigc, long endgc)
{
  float percentGC;

  /* %GC = number of C|G divided by the number of "useful" nucleotides */
  /* The idea is to skip the N's in the computing */
  /* Accumulated sum technique: rest between both positions */
  percentGC = ((float)(GCInfo->GC[endgc] - GCInfo->GC[inigc]))
	/ ((float)(endgc-inigc+1 - (GCInfo->N[endgc] - GCInfo->N[inigc])));

  return (percentGC);
}

/* Counting the frequency of C/Gs or Ns found until reaching very position */
void GCScan(char* s, packGC* GCInfo, long l1, long l2)
{
  long i;

  /* Initializing array values: setting first nucleotide */
  switch(*(s+l1))
	{
	case 'C': 
	  GCInfo->GC[0] = 1;
	  GCInfo->N[0] = 0;
	  break;
	case 'G': 
	  GCInfo->GC[0] = 1;
	  GCInfo->N[0] = 0;
	  break;
	case 'A': 
	  GCInfo->GC[0] = 0;
	  GCInfo->N[0] = 0;
	  break;
	case 'T': 
	  GCInfo->GC[0] = 0;
	  GCInfo->N[0] = 0;
	  break;
	default: 
	  GCInfo->GC[0] = 0;
	  GCInfo->N[0] = 1;
	  break;
	}          

  /* 2. Pre-processing the fragment to get the accumulated sum of values */
  for (i = l1+1; i <= l2; i++)
    {
      switch(*(s+i))
		{
		case 'C': 
		  /* Increasing GC counter, preserve N counter */
		  GCInfo->GC[i-l1] = GCInfo->GC[i-l1-1] + 1;
		  GCInfo->N[i-l1] = GCInfo->N[i-l1-1];
		  break;
		case 'G': 
		  /* Increase GC counter, preserve N counter */
		  GCInfo->GC[i-l1] = GCInfo->GC[i-l1-1] + 1;
		  GCInfo->N[i-l1] = GCInfo->N[i-l1-1];
		  break;
		case 'A': 
		  /* Preserve GC counter, preserve N counter */
		  GCInfo->GC[i-l1] = GCInfo->GC[i-l1-1];
		  GCInfo->N[i-l1] = GCInfo->N[i-l1-1];
		  break;
		case 'T': 
		  /* Preserve GC counter, preserve N counter */
		  GCInfo->GC[i-l1] = GCInfo->GC[i-l1-1];
		  GCInfo->N[i-l1] = GCInfo->N[i-l1-1];
		  break;
		default: 
		  /* Preserve GC counter, increase N counter */
		  GCInfo->GC[i-l1] = GCInfo->GC[i-l1-1];
		  GCInfo->N[i-l1] = GCInfo->N[i-l1-1] + 1;
		  break;
		}          
	}
}

/* Compute the coding potential statistic for a sequence: pre-processing */
/* There are Initial (penta) and Transition (hexa) score matrices: */
/* Transition scores for every position are accumulated sums */
void MarkovScan(char* sequence,
                gparam* gp,
                float* OligoDistIni[3], 
                float* OligoDistTran[3],
                long l1, long l2) 
{
  int OligoLength_1;
  long i;
  int intword;
  short x,cp;
  float previousScore;

  /* Pentanucleotides score: initial values for Markov chains */
  for (i=l1; (i<=l2 && *(sequence+i+gp->OligoLength - 1)) ; i++)
    {
      /* Indexing the initialMarkov with the oligonucleotide */
      intword=OligoToInt(sequence+i,gp->OligoLength,4);

      /* Assign the pentanucleotide score depending on the codon position */
      if (intword>=gp->OligoDim)
		for (x=0;x<3;x++)
		  OligoDistIni[x][i-l1] = NULL_OLIGO_SCORE;
      else 
		for (x=0;x<3;x++) 
		  OligoDistIni[x][i-l1] = gp->OligoLogsIni[x][intword];
    }    
  
  /* Hexanucleotides score: transition values for Markov chains */
  /* Accumulated sum is stored for every position and codon position */
  OligoLength_1=gp->OligoLength+1;
  
  /* For every codon position computing the accumulated sum of scores */
  for (x=0; x<FRAMES; x++)
    {
      previousScore = 0.0;
      /* Codon position and frame are different properties of exons */
      cp = (3-x) % 3;
      
      /* Screening the whole sequence to accumulate the sum in every base */
      for (i=l1; (i<=l2 && *(sequence+i+OligoLength_1 - 1)) ; i++)
		{
		  /* Indexing the array with the oligonucleotide identifier */
		  intword=OligoToInt(sequence+i,OligoLength_1,4);

		  if (intword>=gp->OligoDim_1)
			OligoDistTran[x][i-l1]= previousScore + NULL_OLIGO_SCORE;
		  else
			{
			  /* Accumulating step */
			  OligoDistTran[x][i-l1]=
				previousScore + gp->OligoLogsTran[cp][intword];
			}
		  previousScore = OligoDistTran[x][i-l1];

		  /* Shifting one nucleotide: increase codon position */
		  cp = (cp + 1) % 3;
		}
    }
}


/* Homology to protein score: using homology information (blast HSPs) */
float ScoreHSPexon(exonGFF* exon, 
				   int Strand, 
				   packExternalInformation* external, 
				   long l1, long l2)
{
  int index;
  short trueFrame;
  long iniExon, endExon;
  float Score = 0.0;
  float sum_left = 0.0;
  float sum_right = 0.0;
  long left;
  long right;
  long len_left = 0;
  long len_right = 0;
  long flank = BKGD_SUBTRACT_FLANK_LENGTH;
  /* char mess[MAXSTRING]; */

  
  iniExon = exon->Acceptor->Position - l1 + COFFSET;
  endExon = exon->Donor->Position - l1 + COFFSET ;

  if (Strand == FORWARD)
    index = 0; 
  else
    index = FRAMES;
  
  /* Frame blast definition: according to the sequence start */
  trueFrame = (exon->Acceptor->Position + COFFSET + exon->Frame) % 3;
  trueFrame += index;
  
  /* Access the sr array to obtain the homology score for current score */
  Score = external->sr[trueFrame][(endExon>0)?endExon-1:endExon] - 
    external->sr[trueFrame][(iniExon>0)?iniExon-1:iniExon];
  /* if (Score > 2000){ */
  /*   sprintf(mess,"iniExonRel: %ld endExonRel: %ld   iniExon: %ld  endExon: %ld  Score: %f  ValEnd: %f  ValIni: %f",iniExon,endExon,exon->Acceptor->Position,exon->Donor->Position,Score,external->sr[trueFrame][endExon],external->sr[trueFrame][(iniExon>0)?iniExon-1:iniExon]); */
  /*   	  printMess(mess); */
  /* } */
  if (UTR && flank > 0){
    left = MAX(0,(iniExon - flank));
    right = MIN((l2-l1),endExon + flank);

    if ((iniExon > 0)
	&&strcmp(exon->Type,sSINGLE)
	&&((Strand == FORWARD)?(strcmp(exon->Type,sFIRST)&&strcmp(exon->Type,sUTR3INTERNALHALF)&&strcmp(exon->Type,sUTRTERMINALHALF)):(strcmp(exon->Type,sTERMINAL)&&strcmp(exon->Type,sUTR5INTERNALHALF)&&strcmp(exon->Type,sUTRFIRSTHALF)))
	){
      len_left = (iniExon - left);
      sum_left = external->sr[trueFrame][iniExon] - 
	external->sr[trueFrame][left];

    }
    if (endExon < (l2-l1 + COFFSET)
	&&strcmp(exon->Type,sSINGLE)
	&&((Strand == REVERSE)?(strcmp(exon->Type,sFIRST)&&strcmp(exon->Type,sUTR3INTERNALHALF)&&strcmp(exon->Type,sUTRTERMINALHALF)):(strcmp(exon->Type,sTERMINAL)&&strcmp(exon->Type,sUTR5INTERNALHALF)&&strcmp(exon->Type,sUTRFIRSTHALF)))
	){
      len_right = (right - endExon);
      sum_right = external->sr[trueFrame][right] - 
	external->sr[trueFrame][endExon];
    }
  
    Score = Score - 1.0*((float)(sum_left + sum_right)/((float)(len_left + len_right)/(float)(endExon-iniExon+1)));
    /*   sprintf(mess,"iniExon: %ld   endExon: %ld   sum_left + sum_right: %f   len_left + len_right: %ld   endExon-iniExon+1: %ld  BkgScore: %f   Score: %f",exon->Acceptor->Position,exon->Donor->Position,(sum_left + sum_right),(len_left + len_right),(endExon-iniExon+1),((float)(sum_left + sum_right)/((float)(len_left + len_right)/(float)(endExon-iniExon+1))),Score); */
    /* 	  printMess(mess); */
  }
  return(Score);
}
/* Homology to protein score: using homology information (blast HSPs) */
float GetReadCount(exonGFF* exon, 
				   int Strand, 
				   packExternalInformation* external, 
				   long l1, long l2)
{
  int index;
  short trueFrame;
  long iniExon, endExon;
  float Score;
/*   float kb = 1000.000; */
  iniExon = exon->Acceptor->Position - l1 + COFFSET;
  endExon = exon->Donor->Position - l1 + COFFSET ;

  if (Strand == FORWARD)
    index = 0; 
  else
    index = FRAMES;
  
  /* Frame blast definition: according to the sequence start */
  trueFrame = (exon->Acceptor->Position + COFFSET + exon->Frame) % 3;
  trueFrame += index;
  
  /* Access the sr array to obtain the homology score for current score */
  if ((endExon-iniExon + 1)>0){
      Score = (external->readcount[trueFrame][(endExon>0)?endExon-1:endExon] - 
	    external->readcount[trueFrame][(iniExon>0)?iniExon-1:iniExon]);
    }else{
      Score = 0.0;
    }
  return(Score);
}
/* Computing the score of a list of exons from (Sites, Markov, homology) */
long Score(exonGFF *Exons,
           long nExons,
           long l1,
           long l2,
           int Strand,
	   packExternalInformation* external,
           packHSP* hsp,
           gparam** isochores,
           packGC* GCInfo)
{
  long iniExon, endExon, i, j;
  int exonLen;
  long inigc, endgc;
  short frame;
  short codonPosition;
  long n;
  float scoreMarkov;
  float scoreHSP;
  float exonR;
  float scoreTotal;
  int OligoLength_1;
  float ExonWeight;
  float percentGC;
  int currentIsochore;
  paramexons* p;
  int OligoLength;
  gparam* gp;
  int rss = 0;
/*   char mess[MAXSTRING]; */
/*   float million = 1000000; */
/*   int u12correction; */
/*   u12correction = 0; */
  /* Number of survivor exons after scoring and filtering */
  n=0;
  /* For every exon computing scores: protein coding and homology info */
  for (i=0;i<nExons;i++) 
    {
      /* Measure G+C around the exon to select the best isochore */
      /* NOTE: Stop is not contained in Terminals, Singles and ORFs */
      iniExon=(Exons+i)->Acceptor->Position - l1;
      endExon=(Exons+i)->Donor->Position - l1;
      exonLen=endExon-iniExon+1;
      rss = 0;
      /* 0. Get G+C content of the region around the exon (local) */
      /* selecting the proper isochore to score the exon */
      if (iniExon <= ISOCONTEXT)
		inigc=0;
      else
		inigc=iniExon-ISOCONTEXT;

      if (endExon+ISOCONTEXT >= l2-l1)
		endgc=l2-l1;
      else
		endgc=endExon+ISOCONTEXT;

      percentGC = ComputeGC(GCInfo,inigc,endgc); 
     
      currentIsochore = SelectIsochore(percentGC, isochores);
      gp = isochores[currentIsochore];

      OligoLength = gp->OligoLength;
      OligoLength_1 = OligoLength+1;

	  /* Default selection of params: UTR exons */
	  p = gp->utr;

      /* Selecting parameters according to exon type */
      if (!(strcmp((Exons+i)->Type,sFIRST)))
		p = gp->Initial;
   
      if (!(strcmp((Exons+i)->Type,sINTERNAL)))
		p = gp->Internal;

      if (!(strcmp((Exons+i)->Type,sZEROLENGTH)))
		p = gp->Internal;

      if (!(strcmp((Exons+i)->Type,sTERMINAL)))
		p = gp->Terminal;

      if (!(strcmp((Exons+i)->Type,sSINGLE)))
		p = gp->Single;
      
      if (!(strcmp((Exons+i)->Type,sORF)))
		p = gp->Single;

/*       if (!(strcmp((Exons+i)->Type,sUTRFIRST))) */
/* 		p = gp->utr; */
      
      /* 1. Coding potential score: initial plus accumulated sums */
      /* Checkpoint for exons shorter than a minimum value */
      if ((exonLen < MINEXONLENGTH)
	  || (strcmp((Exons+i)->Type,sFIRST)&&strcmp((Exons+i)->Type,sINTERNAL)&&strcmp((Exons+i)->Type,sTERMINAL)&&strcmp((Exons+i)->Type,sSINGLE)&&strcmp((Exons+i)->Type,sORF))

	  ){
	scoreMarkov = MINSCORELENGTH;
	if (exonLen == 0){scoreMarkov = RSSMARKOVSCORE;}
      }
      else
	{
	  scoreMarkov = 0.0;
	  frame = (Exons+i)->Frame;
         
	  /* Translate frame to position into codon */
	  codonPosition = (3 - frame) % 3;
   
	  /* Assign initial probability: pentanucleotide */
	  scoreMarkov += gp->OligoDistIni[codonPosition][iniExon];
         
	  /* Which one of the three combinations? */
	  j = (iniExon + (3-codonPosition)) % 3;
   
	  /* Accumulating transition probabilities: hexanucleotides */    
	  scoreMarkov +=
	    gp->OligoDistTran[j][(endExon>OligoLength_1)?endExon-OligoLength_1+1 : endExon]
	    - gp->OligoDistTran[j][(iniExon)? iniExon - 1 : 0];
	}

      /* First cutoff: coding potential score */
      if (scoreMarkov >= p->OligoCutoff) 
	{
		  
	  /* 2. Homology to protein score */
	  scoreHSP = 0.0;
	  exonR = 0.0;
	  if (SRP)
            scoreHSP = ScoreHSPexon((Exons+i),Strand,external,l1,l2);
	  if (UTR){
	    exonR = GetReadCount((Exons+i),Strand,external,l1,l2);
/*             scoreHSP = scoreHSP - log(NTMAPPED/1000000); */
/* 	    sprintf(mess,"rpkm: %f len:%d type:%s",exonRPKM,exonLen,(Exons+i)->Type); */
/* 	    printMess(mess); */
	    /* scoreHSP = scoreHSP *(RREADS/MRM); */

	    
	  }
	  /* 3. Total (combined) score */
	  /* Don't want to count shared signals twice - in the case of half exons */
	  if (((Strand == FORWARD)&&(!strcmp((Exons+i)->Type,sUTRFIRSTHALF)||!strcmp((Exons+i)->Type,sUTR5INTERNALHALF)))
	      ||
	      ((Strand == REVERSE)&&(!strcmp((Exons+i)->Type,sUTRTERMINALHALF)||!strcmp((Exons+i)->Type,sUTR3INTERNALHALF))))
	    {
	      scoreTotal = 
		(p->siteFactor * ((Exons+i)->Acceptor->Score))
		+ (p->exonFactor * scoreMarkov) 
		+ (p->HSPFactor * scoreHSP);
	    }else{
	    if(((Strand == REVERSE)&&(!strcmp((Exons+i)->Type,sUTRFIRSTHALF)||!strcmp((Exons+i)->Type,sUTR5INTERNALHALF)))
	       ||
	       ((Strand == FORWARD)&&(!strcmp((Exons+i)->Type,sUTRTERMINALHALF)||!strcmp((Exons+i)->Type,sUTR3INTERNALHALF))))
	      {
		scoreTotal = 
		  (p->siteFactor * ((Exons+i)->Donor->Score))
		  + (p->exonFactor * scoreMarkov) 
		  + (p->HSPFactor * scoreHSP);
	      }else{
	      scoreTotal = 
		(p->siteFactor * ((Exons+i)->Acceptor->Score + (Exons+i)->Donor->Score))
		+ (p->exonFactor * scoreMarkov) 
		+ (p->HSPFactor * scoreHSP); 
	    }
	  }
	  /* Second cutoff- final score */
	  if (scoreTotal >= p->ExonCutoff) 
	    {
	      Exons[n]=Exons[i];

	      /* -E: increase/decrease current ExonWeight parameter */
	      if (EW == NOVALUE)
		ExonWeight = p->ExonWeight;
	      else
		ExonWeight = p->ExonWeight + EW;

/* 	      ExonWeight = p->ExonWeight; */
/* 	      if (EW != NOVALUE){ */
/* 		ExonWeight = ExonWeight + EW; */
/* 	      } */
	      if ((U12EW != NOVALUE)&&(((Exons+i)->Acceptor->class != U2) && ((Exons+i)->Donor->class != U2))){	    
		ExonWeight = ExonWeight + U12EW;			       
	      }
	      (Exons+n)->Score = scoreTotal + ExonWeight;
	      (Exons+n)->PartialScore = scoreMarkov;
	      (Exons+n)->HSPScore = scoreHSP;
	      (Exons+n)->R = exonR;
/* 	      sprintf(mess,"rpkm: %f",(Exons+n)->R); */
/* 	      printMess(mess); */
	      n++;
	    }
	}
    }
  return(n);
}

/* Management function to score and filter exons */
void ScoreExons(char *Sequence, 
                packExons* allExons, 
                long l1,
                long l2,
                int Strand,
		packExternalInformation* external,
                packHSP* hsp,
                gparam** isochores,
                int nIsochores,
                packGC* GCInfo)
{
  long i;
  char mess[MAXSTRING];

  /* Fill in the temporary Markov arrays (pre-processing) */
  for(i=0; i<nIsochores; i++)
    {
      /* Filling OligoDistIni and OligoDistTran */
      printMess("Preprocessing coding potential scores");
      MarkovScan(Sequence, isochores[i], 
				 isochores[i]->OligoDistIni, 
				 isochores[i]->OligoDistTran, 
				 l1, l2);
    }

  /* Fill in the temporary HSP arrays (pre-processing) */
  /* GENIS hack */
/*   if (SRP) */
/* 	{ */
/* 	  if (UTR){ */
/* 	    printMess("Preprocessing read information: step 1"); */
/* 	    ReadScan(external,hsp,Strand,l1,l2); */
/* 	  }else{ */
/* 	    printMess("Preprocessing homology information: step 1"); */
/* 	    HSPScan(external,hsp,Strand,l1,l2); */
/* 	  } */

/* 	  printMess("Preprocessing homology information: step 2"); */
/* 	  HSPScan2(external,hsp,Strand,l1,l2); */
/* 	} */
  
  /* 2. Ready for Score and Filter Exons? */
  printMess("Scoring and filtering exons");
  
  allExons->nInitialExons = Score(allExons->InitialExons,
								  allExons->nInitialExons,
								  l1, l2, Strand, 
								  external, hsp, 
								  isochores, GCInfo);
  sprintf(mess,"Initial Exons \t\t%8ld", allExons->nInitialExons);
  printRes(mess); 

  allExons->nInternalExons=Score(allExons->InternalExons,
								 allExons->nInternalExons, 
								 l1, l2, Strand, 
								 external, hsp, 
								 isochores, GCInfo);
  sprintf(mess,"Internal Exons \t\t%8ld", allExons->nInternalExons);
  printRes(mess); 
  if (RSS){
    allExons->nZeroLengthExons=Score(allExons->ZeroLengthExons,
				     allExons->nZeroLengthExons, 
				     l1, l2, Strand, 
				     external, hsp, 
				     isochores, GCInfo);
    sprintf(mess,"Zero-length Exons \t\t%8ld", allExons->nZeroLengthExons);
    printRes(mess); 
  }
  allExons->nTerminalExons=Score(allExons->TerminalExons,
								 allExons->nTerminalExons,
								 l1, l2, Strand, 
								 external, hsp, 
								 isochores, GCInfo);
  sprintf(mess,"Terminal Exons \t\t%8ld", allExons->nTerminalExons);
  printRes(mess);  
    
  allExons->nSingles=Score(allExons->Singles,
						   allExons->nSingles,
						   l1, l2, Strand, 
						   external, hsp, 
						   isochores, GCInfo);
  sprintf(mess,"Singles \t\t%8ld", allExons->nSingles);
  printRes(mess);

  if (scanORF)
    {
      allExons->nORFs=Score(allExons->ORFs,
							allExons->nORFs,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"ORFs \t\t\t%8ld", allExons->nORFs);
      printRes(mess);
    }
  if (UTR)
    {
      allExons->nUtrInitialExons=Score(allExons->UtrInitialExons,
							allExons->nUtrInitialExons,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"UTR Initial Exons \t%8ld", allExons->nUtrInitialExons);
      printRes(mess);

      allExons->nUtrInitialHalfExons=Score(allExons->UtrInitialHalfExons,
							allExons->nUtrInitialHalfExons,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"UTR Initial Half Exons \t%8ld", allExons->nUtrInitialHalfExons);
      printRes(mess);

      allExons->nUtrInternalExons=Score(allExons->UtrInternalExons,
							allExons->nUtrInternalExons,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"UTR Internal Exons \t%8ld", allExons->nUtrInternalExons);
      printRes(mess);

      allExons->nUtr5InternalHalfExons=Score(allExons->Utr5InternalHalfExons,
							allExons->nUtr5InternalHalfExons,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"UTR 5' Int. Half Exons \t%8ld", allExons->nUtr5InternalHalfExons);
      printRes(mess);

      allExons->nUtr3InternalHalfExons=Score(allExons->Utr3InternalHalfExons,
							allExons->nUtr3InternalHalfExons,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"UTR 3' Int. Half Exons \t%8ld", allExons->nUtr3InternalHalfExons);
      printRes(mess);

      allExons->nUtrTerminalHalfExons=Score(allExons->UtrTerminalHalfExons,
							allExons->nUtrTerminalHalfExons,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"UTR Term. Half Exons \t%8ld", allExons->nUtrTerminalHalfExons);
      printRes(mess);

      allExons->nUtrTerminalExons=Score(allExons->UtrTerminalExons,
							allExons->nUtrTerminalExons,
							l1, l2, Strand, 
							external, hsp, 
							isochores, GCInfo);
      sprintf(mess,"UTR Terminal Exons \t%8ld", allExons->nUtrTerminalExons);
      printRes(mess);
    }
      
    
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>SearchEvidenceExons.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Management of how many annotations are going to be included in the
current split together with ab initio predictions, depending on their
positions (range l1,l2).
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void SearchEvidenceExons(packExternalInformation* p, 
                         packEvidence* evidence,
                         long l2)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Extracting the block (list) of annotations useful to 
integrate in the current fragment with the ab initio predictions. 
This block is defined by the counters i1vExons and i2vExons.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void SwitchCounters(packExternalInformation* p)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
Prepare to process the next block of annotations from i2vExons up to forward
in the following fragment of sequence.
</font>
</div>
</td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void resetEvidenceCounters(packExternalInformation* p)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
First block of annotations to be processed.
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)
</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: SearchEvidenceExons                                          *
*                                                                        *
*   Extracting evidence exons between (l1, l2) for the current split     *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

/*  $Id: SearchEvidenceExons.c,v 1.10 2011-01-13 11:06:16 talioto Exp $  */

#include "geneid.h"

/* Looking for annotations to include with current ab initio predictions */
void SearchEvidenceExons(packExternalInformation* p, 
						 packEvidence* evidence,
						 long l2)
{
  long i;
  
  /* Evidences with acceptor higher than l2 will be ignored */
  i = p->i1vExons;
  while ((i < evidence->nvExons) && ((evidence->vExons+i)->Acceptor->Position + (evidence->vExons+i)->offset1) <= l2)
    i++;
  
  p->i2vExons = i;
  
  p->ivExons = p->i2vExons - p->i1vExons;
}

/* Processing next block of annotations */
void SwitchCounters(packExternalInformation* p)
{
  p->i1vExons = p->i2vExons;
}

/* Reset counters in packEvidence for the next input sequence */
void resetEvidenceCounters(packExternalInformation* p)
{
  p->i1vExons = 0;
  p->i2vExons = 0;
}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>Setratios.c</summary>
<br>
<details close>
<summary>Description</summary>
<p>
<table width="700" cellpadding="10" border="0">
<tbody><tr>
<td bgcolor="orange"><font size="3" face="arial black">Description:</font></td>
</tr><tr>
<td>
<div class="bulk"><font size="2" face="arial black">
Estimate the amount of predicted signals and exons in a subsequence of length
<i>min</i>(L,LENGTHSi), from the defined values (RSITES, REXONS) in the include file.
Whether L is longer than LENGTHSi or not, space to backup some inter-fragments
information would be required as well because the sequence will be divided
and processed into (L / LENGTHSi) splits.
</font>
</div>
</td>
</tr><tr>
<td bgcolor="orange"><font size="3" face="arial black">Briefing:</font></td>
</tr><tr>
<td><font size="4" face="courier" color="red">
<pre>void SetRatios(long* NUMSITES,
               long* NUMEXONS,
               long* MAXBACKUPSITES,
               long* MAXBACKUPEXONS,
               long L)
</pre>
</font>
</td>
</tr><tr>
<td bgcolor="skyblue">
<div class="bulk"><font size="2" face="arial black">
From the defined values (geneid.h) RSITES, REXONS, RBSITES, RBEXONS, 
and length of the input sequence, an estimation for the amount of
signals and exons of (every type) is computed, in order to ask for
enough memory to allocate them, producing the values NUMSITES, NUMEXONS,
MAXBACKUPSITES, MAXBACKUPEXONS.
<font color="red">(Note: NUMEXONS will be modified
before asking the memory, by using the ratios RSINGL, RFIRST, RINTER, RTERMI and
RORF according to the type of exon because some types are more likely to find
than others)
</font>
</font>
</div>
</td>
</tr></tbody></table>

<br></p>

[Back to top](#top)

</details>
<details close>
<summary>Code</summary>

```
/*************************************************************************
*                                                                        *
*   Module: SetRatios                                                    *
*                                                                        *
*   Stablish maximum allowed number of signals and exons per split       *
*                                                                        *
*   This file is part of the geneid 1.4 distribution                     *
*                                                                        *
*     Copyright (C) 2006 - Enrique BLANCO GARCIA                         *
*                          Roderic GUIGO SERRA                           *
*                          Tyler   ALIOTO                                * 
*                                                                        *
*  This program is free software; you can redistribute it and/or modify  *
*  it under the terms of the GNU General Public License as published by  *
*  the Free Software Foundation; either version 2 of the License, or     *
*  (at your option) any later version.                                   *
*                                                                        *
*  This program is distributed in the hope that it will be useful,       *
*  but WITHOUT ANY WARRANTY; without even the implied warranty of        *
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
*  GNU General Public License for more details.                          *
*                                                                        *
*  You should have received a copy of the GNU General Public License     *
*  along with this program; if not, write to the Free Software           * 
*  Foundation, Inc., 675 Mass Ave, Cambridge, MA 02139, USA.             *
*************************************************************************/

#include "geneid.h"

extern int BEG;

/* NUMSITES, NUMEXONS:
From the defined values RSITES, REXONS (geneid.h) and length of sequence,
an estimation for the amount of predicted signals and exons (any type) is
computed in order to ask for enough memory to allocate them */

/* MAXBACKUPSITES, MAXBACKUPEXONS:
From the defined values RBSITES, RBEXONS (geneid.h) and length of sequence,
an estimation for the amount of signals and exons (any type), necessary
to restore the prediction between 2 splits, is computed in order to ask
for enough memory to allocate them */

void SetRatios(long* NUMSITES,
               long* NUMEXONS,
               long* MAXBACKUPSITES,
               long* MAXBACKUPEXONS,
               long L)
{
  /* L is the estimated length of input DNA sequence */
  /* LENGTHSi is the length splitting */
  if (L < LENGTHSi)
    {
      /* Short sequences processed as a whole: only one split */
      *NUMSITES = L / RSITES + BASEVALUESITES_SHORT;
      *NUMEXONS = L / REXONS + BASEVALUEEXONS_SHORT;

      /* There is no need to divide the sequence */
      *MAXBACKUPSITES = 0;
      *MAXBACKUPEXONS = 0;
    }
  else
    {
      /* Long sequences must be divided into several fragments */
      *NUMSITES = LENGTHSi / RSITES;
      *NUMEXONS = LENGTHSi / REXONS;     

      /* Information inter-split predictions must be saved */ 
      *MAXBACKUPSITES = (L / RBSITES) + BASEVALUESITES_LARGE; 
      *MAXBACKUPEXONS = (L / RBEXONS) + BASEVALUEEXONS_LARGE; 
    }

}
```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>

---

<details close>
<summary>SortExons.c</summary>
<br>
<details close>
<summary>Description</summary>

</details>
<details close>
<summary>Code</summary>

```

```

<br></p>
[Back to top](#top)
</details>

[Back to top](#top)

</details>