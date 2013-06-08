* **TODO 1** : Start with Ruby and try the libraries I'll be using in the project. Curious about sequenceserver. 

* **TODO 2** : Prepare some BLAST alignment to be used in several tests and algorithm comparisons.

* **TODO 3** : YAML format

* **Issue 1** : BLAST output gives only the part of the gene from the database that matches the input sequence. However, I need the whole gene (with a sub-sequence that matches). Do something to get the whole gene, not partial gene.

* **Issue 2** : Test if T distribution works for length analysis. Decide what method to use in length validation.

* **Issue 3 [Yannick]** :  Clustal gives bad alignments. Mafft-linsi is probably more appropriate.<br>
[Monica]: I tried MUSCLE tool to align sequences an as I know, it uses an implementation of CLustalW. But I'll check your suggestion too, and decide what alignment algorithm to use

* **Issue 4 [Yannick]** : PSWM -> why not use HMMer?<br>
[Monica]: Yes, it's an option to take into consideration.
