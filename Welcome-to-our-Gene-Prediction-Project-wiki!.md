Details about the project's progress during the Community Bonding period can be found [here](https://github.com/monicadragan/gene_prediction/wiki/Community-Bonding).<br>
Details about the project's progress during the Coding period can be found [here](https://github.com/monicadragan/gene_prediction/wiki/Project-Diary).
<br><br>

**Look forward to showing you a functional application soon!**<br>
Meanwhile, you can [clone](https://github.com/monicadragan/gene_prediction) the last functional version of the application and read more about the project. **Your feedback is welcome!**

**Authors**
***
* GSoC student: [Monica Dragan](swarm.cs.pub.ro/~mdragan/gsoc2013/Monica_Dragan_CV.pdf)
* Mentors: [Anurag Priyam](https://plus.google.com/114122400102590087616/about) and [Yannick Wurm](http://yannick.poulet.org/)

**Abstract**
***
The goal of the project is to validate predicted genes obtained by laboratory sequencing, by computing a confidence score and suggesting possible errors and untrusted regions in the sequence. The results of the prediction validation will make evidence about how the sequencing curation may be done and can also be useful in improving / trying new approaches for gene prediction tools.

**Background and Approach**
***
Genome sequencing is now possible at almost no cost. However, obtaining accurate gene predictions remains a target hard to achieve with the existing biotechnology. The goal of this project is to create a tool  that identifies potential problems with the predicted genes, in order to make evidence about how the gene curation can be made or whether a certain predicted gene may not be considered in other analysis. Also, the prediction validation could be used for improving the results of the existing gene prediction tools.

The application takes as input a collection of mRNA / protein predictions and identifies potential problems with each sequence, by matching and comparing them with sequences available in trusted databases. The tool will determine if the following errors were made in the predicted sequence: the occurrence of  insertions or deletions and the absence of some regions conserved among a high number of individuals or species.


    VALIDATION 2: Detection of the gaps and extra section that appear in the predicted sequence, according to the reference sequence set.

    VALIDATION 1: Whether the predicted sequence has an acceptable length. If not, concatenation of multiple sequences / removal of the start/end of the section needed to be done.

    VALIDATION 3: Detection of the presence (or absence) of the conserved regions of the reference sequence set in the predicted sequence.

The target users of this tool are the Biologists that want to validate the data obtained in their own laboratories. The application will be be easily installable as a RubyGem.

<br><br>
_More details can be found in the project's [proposal](http://www.google-melange.com/gsoc/proposal/review/google/gsoc2013/mdragan/11001)._



 
