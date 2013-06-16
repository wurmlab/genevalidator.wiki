Details about the project's progress during the Community Bonding period can be found [here](https://github.com/monicadragan/gene_prediction/wiki/Community-Bonding).<br>
Details about the project's progress during the Coding period can be found [here](https://github.com/monicadragan/gene_prediction/wiki/Project-Diary).
<br><br>

**Look forward to showing you a functional application soon!**<br>
Meanwhile, you can [clone](https://github.com/monicadragan/gene_prediction) the last functional version of the application and read more about the project. **Your feedback is welcome!**

** Authors **
***
* GSoC student: [Monica Dragan](swarm.cs.pub.ro/~mdragan/gsoc2013/Monica_Dragan_CV.pdf)
* Mentors: [Anurag Priyam](https://plus.google.com/114122400102590087616/about) and [Yannick Wurm](http://yannick.poulet.org/)

** Abstract **
***
The goal of the project is to validate predicted genes obtained by laboratory sequencing, by computing a confidence score and suggesting possible errors and untrusted regions in the sequence. The results of the prediction validation will make evidence about how the sequencing curation may be done and can also be useful in improving / trying new approaches for gene prediction tools.

** Background and Project goals **
***
Genome sequencing is now possible at almost no cost. However, obtaining accurate gene predictions remains a target hard to achieve with the existing biotechnology. The goal of this project is to create a tool  that identifies potential problems with the predicted genes, in order to make evidence about how the gene curation can be made or whether a certain predicted gene may not be considered in other analysis. Also, the prediction validation could be used for improving the results of the existing gene prediction tools.

The application takes as input a collection of mRNA / protein predictions and identifies potential problems with each sequence, by matching and comparing them with sequences available in trusted databases. The tool will determine if the following errors were made in the predicted sequence: the occurrence of  insertions or deletions and the absence of some regions conserved among a high number of individuals or species.


    VALIDATION 2: Detection of the gaps and extra section that appear in the predicted sequence, according to the reference sequence set.

    VALIDATION 1: Whether the predicted sequence has an acceptable length. If not, concatenation of multiple sequences / removal of the start/end of the section needed to be done.

    VALIDATION 3: Detection of the presence (or absence) of the conserved regions of the reference sequence set in the predicted sequence.

The target users of this tool are the Biologists that want to validate the data obtained in their own laboratories. The application will be be easily installable as a RubyGem.

<br><br>
_More details can be found in the project's [proposal](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2013/mdragan/11001)._

{|border="1" cellpadding="5" cellspacing="0" align="left" 
|-
! scope="col" style="background:#efefef;" width = 70%| Obiectiv
! scope="col" style="background:#efefef;" | Observatii
|-
! style="background:#0b0b0b;"|<b><font color = red>Saptamana 21-25 ianuarie</font></b>
! style="background:#0b0b0b;"|
|-
|Interfata grafica cu urmatoarele functionalitati: reprezentare grafica:<br>
* pair imbalance si cumulated phase
* filtru median si mediu
* global alignment
|
|-

! style="background:#0b0b0b;"|<b><font color = red>Saptamana 11-15 febriarie</font></b>
! style="background:#0b0b0b;"|
|-
|Documentatie Wiki:
*statistici
*centralizare informatii paper-uri
|
|-
! style="background:#0b0b0b;"|<b><font color = red>Saptamana 18-22 febriarie</font></b>
! style="background:#0b0b0b;"|
|-
|TODO:
* statistici pe fiecare tara in parte (de luat statistici pe termen lung - gasesti la referintele pt statisticile din 2030) pentru tarile care au fost analizate in papers: India, SUA, Canada, Bangladesh, Romania (aici ai pe judete)
* de luat din genbank, 1000 genomes si HapMap toate genele susceptibile
* arbore phylogenetic in java
* incercare de HMM pentru aceeasi gena de la subiecyi diferiti
|
|-

! style="background:#0b0b0b;"|<b><font color = red>Saptamana 3-7 iunie</font></b>
! style="background:#0b0b0b;"|
|-
|
* pune pe GIT
* de terminat refactorizarea codului
* modificare filtrare GUI
* tratarea erorilor
* applet
* modificare baza de date cu adaugare de campuri: nationalitate, baza de date
* multiple alignment: muscle & euristici
* testare multiple alignment cu Mafft-linsi 
* testare pe multiple alignment cu gene pe populatii din 1000 genome
<br>
Posibile impunatatiri GUI:
* upload direct dupa ascention no sau nume
* upload mai multe secvente din fasta
* precalculari
|
|-

! style="background:#0b0b0b;"|<b><font color = red>Saptamana 10-14 iunie</font></b>
! style="background:#0b0b0b;"|
|-
|
* HMM
* PWSM ca la proteine
* Creare de un prim model sttaistic
* Testare, gasire de date de test
* Incep documentatia
|
|-

! style="background:#0b0b0b;"|<b><font color = red>Saptamana 17-21 iunie</font></b>
! style="background:#0b0b0b;"|
|-
|
|
|-

! style="background:#0b0b0b;"|<b><font color = red>Saptamana 24-28 iunie</font></b>
! style="background:#0b0b0b;"|
|-
|
|
|-

! style="background:#0b0b0b;"|<b><font color = red>Saptamana 1-3 iulie</font></b>
! style="background:#0b0b0b;"|
|-
|Finalizare, printare documentatie
|
|-



|}


 
