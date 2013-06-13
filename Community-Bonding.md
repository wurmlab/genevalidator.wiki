* **TODO 1** : Start with Ruby and try the libraries I'll be using in the project. Curious about sequenceserver. 
<br><br>[DONE]: ruby overall tutorials, optparse use, wrote some implementation

* **TODO 2** : Prepare some BLAST alignment to be used in several tests and algorithm comparisons.
<br>--- Yannick suggested some databases<br>
[1] http://www.antgenomes.org/downloads/SI2.2.3.fa.zip<br>
[2] ftp://ftp.ensembl.org/pub/release-71/fasta/ornithorhynchus_anatinus/<br>
[3] http://hymenopteragenome.org/nasonia/nasonia_genome_consortium/data/Nvit_OGSv1.2_rna.fa.gz<br>

* **TODO 3** : YAML format
* **TODO 4** : Project Homepage on Wiki

* **Issue 1** : BLAST output gives only the part of the gene from the database that matches the input sequence. However, I need the whole gene (with a sub-sequence that matches). Do something to get the whole gene, not partial gene.
<br><br>[Solution]: Accession number of the genes and whole gene lengths are given in the BLAST output. In order to get the whole reference gene, blastdbcmd can be called, but the search database may be download on the local computer (which I did). But for the moment I use blastn and blastp with -remote option. Parameters used in command line call are the same with the default parameters used in blast web interface (except e-value which is set to 1e-5). Still have problems with sc-match and sc-mismatch parameters, which cannot be set via command line call.

* **Issue 2** : Test if T distribution works for length analysis. Decide what method to use in length validation.
<br><br>[DONE]: Until now I tried and tested 1D hierarchical clustering of an array of lengths (the lengths of the sequences given by BLAST). Initially each length number belongs to a separate cluster. Each iteration, the closest clusters (adjacent in the vector) are merged. The clustering stops when a cluster containing at least half of the sequences in the vector is obtained (this property is called density of the cluster) or if at a certain point, the distance between the closest clusters is higher than a threshold (i.e 25% of the maximum length of the sequences in the vector). If the predicted sequence length lies among the most dense cluster, this is good. Otherwise, we'll see...

* **Issue 3 [Yannick]** :  Clustal gives bad alignments. Mafft-linsi is probably more appropriate.<br>
<br>-- could try the multiple sequence alignment from bioRuby (but this is an implementation of ClustalW) to see how long it takes. Try Mafft-linsi (look over the algorithm or just call from Ruby the C implementation of Mafft just like I did with BLAST). But this later...

* **Issue 4 [Yannick]** : PSWM -> why not use HMMer?<br>
<br>-- working on this in the following days
