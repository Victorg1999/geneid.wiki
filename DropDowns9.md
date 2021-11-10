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
</details>

--- 

<details close>
<summary>account.c</summary>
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
</details>