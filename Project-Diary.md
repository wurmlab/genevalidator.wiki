### Timeline

<table border="1" width = 100% cellspace = 0>
<tr>
         <td><b>Already DONE</b></td>
         <td><b>TODO this week</b></td>
         <td><b>Potential Issues</b></td>
         <td><b>Observations / Feedback</b></td>
</tr>
<tr>
         <th colspan="4">Week 1: 17-21 June</th>
</tr>
<tr>
<td valign="top" align = "left">
<ul>
<li> Setup standalone BLAST and nr (non-redundant) NCBI database
<li> Arguments validation (with Ruby OptParse)
<li> XML BLAST output retrieve in Ruby
<li> Hierarchical clustering of the reference sequence lengths
</ul> 
</td>
         <td valign="top"  align = "left"> 
<ul>
<li>    Develop the skeleton of the application 
<li>    Parse the XML output of BLAST
<li>    Get gene by accession number for each reference gene (blastdbcmd)
<li>    Populate the data structures used for predicted and reference sequences with: length, sequence, alignment, database, gene name, species, type, hit ratio, E-value
<li>    Create a data-set with some relevant input tests
</ul></td>
         <td valign="top" align = "left"> 
<ul>
<li> Sometimes command line BLAST output is truncated.
</ul>
</td>
         <td valign="top" align = "left"> 
<ul>
<li>Databases with predicted genes<br>
[1] <a href = "http://www.antgenomes.org/downloads/SI2.2.3.fa.zip"> proteins </a> <br>
[2] <a href = "ftp://ftp.ensembl.org/pub/release-71/fasta/"> animals </a> <br>
[3] <a href = "http://hymenopteragenome.org/nasonia/nasonia_genome_consortium/data/Nvit_OGSv1.2_rna.fa.gz"> genes </a> 
</ul>
</td>
</tr>
<tr></tr>
<tr align = "left">
<td colspan="4" >
<b>Project progress:</b>
<ul>
<li><b>Monday:</b> Download sequences via http get with NCBI E-utilities from the application. Created structures for sequences. Split code into multiple source files. Installed bio-blastxmlparser.
<li><b>Tuesday:</b> Parsed blast xml output and populated the data structures. Mapped the predicted gene to the reference genes (start end hit offset); this info is also available in the xml (Hsp_hit-from/to tags) but I wanted to verify. Integrated the clusterization with the data type used for sequences. For the moment I skip the blasting step because it takes too long for the testing part (I use blast xml output file as input). But the blasting part works, too. <b>Left to do:</b> get info about the predicted sequence (not sure how to do this in case I skip blast - but it's not a big problem) and I would like to see a visual representation of the predicted gene mapping to the reference genes.
<li><b>Wednesday:</b> Displayed from blast the histogram of the length distribution. Left todo: compute a p-value for the clusterization, change from blastp to blastx, make a test data-set with outputs calculated by hand.
<li><b>Thursday:</b>
Here it is what I worked on today:<br>
0* changed blastn to blastx<br>
1* prepared the test dataset, in test_dataset folder. It contains mRNA and proteins from 2 species of ants (from Yannick) and cow (which is very common in trusted databases - I will have a lot out output from blast here). I selected small, medium and long length sequences, and different quality predictions (for Solenopsis invicta the quality was specified in the FASTA header)<br>
A list is here:<br>
https://github.com/monicadragan/gene_prediction/blob/development/test_dataset/test_dataset.txt
2* verified the hierarchical clustering algorithm and it works as I wanted it to work. The cluster merging stops when one of the clusters has more than 50% from the data.<br>
3* plotted the histogram (each cluster has different colour). The reference cluster is in red. The predicted length is displayed by a black line. You have to install rinruby gem to make the script work. The plot will appear in a different window.<br>
$ ruby prediction.rb -t mrna -skip_blast test_dataset/output_cow_prot1.xml<br><br>

Some plots here:
https://github.com/monicadragan/gene_prediction/blob/development/test_dataset/plot/output_prot1.xml.png <- negative<br>
https://github.com/monicadragan/gene_prediction/blob/development/test_dataset/plot/output_prot2.xml.png <- negative<br>
https://github.com/monicadragan/gene_prediction/blob/development/test_dataset/plot/output_prot3.xml.png <- negative<br>
https://github.com/monicadragan/gene_prediction/blob/development/test_dataset/plot/output_prot8.xml.png <- low quality prediction, but positive result<br>
https://github.com/monicadragan/gene_prediction/blob/development/test_dataset/plot/output_cow_prot1.xml.png <- positive<br>
<li><b>Friday: </b> documentation on p-value (excellent tutorial: http://labstats.net/articles/pvalue.html), t-test, and so on. modified the application to take multiple sequences from a single fasta file. Not sure how to properly compute a confidence percentage yet. Blog of the project.
</ul>
</td>
</tr>

<tr>
         <th colspan="4">Week 2: 24-28 June</th>
</tr>
<tr>
         <td><ul>
<li>Hierarchical clusterization for blasted sequences
<li>Histogram of the length distribution

</ul></td>
         <td>
<b>VALIDATION 1:</b> Length validation
<ul>
<li> Add some plant sequences in the dataset
<li> Decide on a proper way to calculate a confidence percentage for the predicted length
<li> Try Anurag's suggestion: clustering by start end end alignment offsets
<li> Provide relevant YAML output
<li> Error treatement (partially done)
<li> Try & Test & Write Documentation

</ul></td>
         <td>Most of the sequences tested have the length far from the most dense cluster. Are they really not to be trusted?</td>
         <td><ul></ul></td>
</tr>
<tr></tr>
<tr align = "left">
<td colspan="4" >
<b>Project progress:</b>
<ul>
<li><b>Monday, Tuesday:</b> <br>
** plotted the position of the hit region in the original reference gene (there are some tags in the xml with the start and end hit offsets). A corresponding file is generated, along with the histogram. You can see the plots for Solenopsis invicta here [2]. Maybe we will use this further, but I was just curious where the prediction matches the reference.<br><br>
** computed the "silhouette score" of a length, according to [1], chapter 3.2.1. As written in the article: the silhouette measures how well
matched an object is to the other objects in its own cluster versus how well matched it would be if it were moved to other cluster. The values of the silhouette score are between 1 and -1; 1=fits the cluster very well and -1 the contrary.
** formatted the output of the console (with printf, I did not use logging or YAML)

<li><b>Wednesday: </b>
**configured R for preprocessCore library <br>
**tried the non-parametric t-test in R:<br>
#normalization<br>
# I put my distribution intr o column matrix<br>
# I add the queryLength to the distribution to get its normalized value<br>
x = matrix(c(raw_hits), ncol=1)<br>
# genetate a target distribution my data will be normalized to<br>
# the standard deviation of the targer distribution is the same with the sd of my data <br>
target = rnorm(1000, m=cluster_mean, sd=sd(raw_hits))
#normalization<br>
library(preprocessCore)<br>
hits = normalize.quantiles.use.target(x,target,copy=TRUE)<br>
#get the normalized queryLength<br>
queryLength = tail(hits, n=1)[1]<br>
# remove the queryLength form the distribution<br>
hits = hits[1:length(hits)-1]<br>
#get the p-value after the t-test<br>
t.test(hits - queryLength)$p.value<br>

<li><b>Thursday, Friday: </b>
code refactoring, split the blast class, added class for single query, efficient memory use when blasting fasta files (by file seek), error handling. Left to do: YAML, generated file names, update readme, add query subrange functionality - it really helps me for testing.
</ul>
</td>
</tr>
<tr>
         <th colspan="4">Week 3: 1-5 July</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li>Checking if there is evidence that the predicted gene actually represents a merge of two different genes. Find test examples for this.
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr></tr>
<tr align = "left">
<td colspan="4" >
<b>Project progress:</b>
Things done: Frame reading validation, merge gene validation, data-sets for testing merge gene validation for the cases: gene merge ->-> and -><-, gene duplication, reading frame inconsistency (this was not easy stuff...). Also code re-factorization according to code reviews from the guys from SciRuby community (thanks to Pjotr)<br>
Left to do: correct the merge gene validation (consider all the hsps), add a new simple length validation (apart from the one with the most dense interval), make artificial tests, replace the headers from the fastas with relevant info (i.e what output should I expect), replace headers of the table columns so that they do not contain spaces.
Would like to do: provide additional info in a YAML file, display line number where the exception ocured in the error handler, check type, check if the user uses --skip_blast parameter correctly.

</tr>

<tr>
         <th colspan="4">Week 4: 8-12 July</th>
</tr>
<tr>
         <td><ul><li>gene merge validation (with a little bug)
<li> reading frame validation
<li> output table in the console
</ul></td>
         <td><ul>

INITIALLY WAS:
<li>Continue with multiple alignment
<li>Build the PSWM/HMM statistical model
<li>Try & Test & Write Documentation<br>
BUT WE WILL:<br>
finish stuff from the previous week and deliver the first usable application. Make artificial tests. See what the others think. In we have time we start thinking about extra sequences / gaps.
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr>
         <th colspan="4">Week 5: 15-19 July</th>
</tr>
<tr>
         <td><ul>
Five validations ready:
<li> Length validation (clustering & ranking)
<li> Gene merge validation
<li> Reading frame validation
<li> Duplication validation
</ul>
Also console along with html and yaml outputs are available and setable through cmd arguments. + unit tests for some cluterization functionalities.</td>
         <td><ul>
<li>Tuesday: label tests and make automatic testing
<li> Wednesday: test and label queries from 2 releases of honey bee. Remove identical hits (avoid circular validation)
<li> Thursday: start creating the biogem
<li> Friday & Weekend: finish unit testing & code refactory OR start with multiple alignment of the hits (HMM possibly).
</ul></td>
         <td><ul>Circular validation occures because some of the predictions we use are part of public databases, even without being curated. An idea is to limit the search to uniprot and swissprot databases (currently using nr - nonredundant - database)</ul></td>
         <td><ul>
Comparative analysis between releases:<br>
<li>
<a href = "http://hymenopteragenome.org/drupal/sites/hymenopteragenome.org.linepithema/files/data/"> Argentine ant </a>
<li> <a href = "http://hymenopteragenome.org/beebase/?q=download_sequences"> Honey Bee </a> 
 
</ul></td>
</tr>

<tr>
         <th colspan="4">Week 6: 22-26 July</th>
</tr>
<tr>
         <th colspan="4"><b>Holiday. Summer camp.</b></th>         
</tr>

<tr>
         <th colspan="4">Week 7: 29 July - 2 August</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li><b>Prepare the midterm report</b><br>
What have been done:<br>
<li> finalized ORF validation (works similar to the ncbi orf validation [1])
<li> improved html output<br>
http://swarm.cs.pub.ro/~mdragan/gsoc2013/solenopsis_length_test/html/
<li> added unit tests ($ rake test)
<li> added statistic tests (test_output directory) - count positive/ false positive, false negative results
<br>$ rake output FILE="data/solenopsis_length_test/prot_Solenopsis_invicta" TYPE="protein"
<li> generated documentation
<li> code refactoring
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 8: 5-9 August</th>
</tr>
<tr>
         <td>Things already done:
<ul><li> ORF validation (works similar to the ncbi orf validation)  
<li>basic ruby gem with unit tests, statistics, documentation
<li>console, html, yaml output
</ul></td>
         <td><ul>
<li> fix the remaining issues:<br>
https://github.com/monicadragan/gene_prediction/wiki/Bugs-and-ants
<li> start with multiple alignment in order to be able to add new validation tests: highlight the extra regions/gaps in the prediction & check if the conserved regions
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 9: 12-16 August</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li> Continue with multiple alignment. 
<li> Process information from the MA: detect gaps, extrasections, etc 
<li> New valdiation tests.
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 10: 19-23 August</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td>
<ul>
<li>test 2 releases of predictions from zebra fish and argentine ant and plot the results in a way that highlights the (expected) improvements in the more recent releases.
<li> started to generate plots with d3 javascript (this will replace the current plors in R and make the tool faster)
</ul></td>
         <td><ul>There was not much difference between the two releases (we would need the exact curated ones to compare the results). Contact one of the biologist biocurators.</ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 11: 26-30 August</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
Integrate the plots in the html output (generated from the ruby code). Generate 3 types of json files corresponding to the data for the 3 plot functions: scatter plot, lines and bar plots.
</ul></td>
         <td><ul>D3js plots cannot be vizualized from Chrom browser unless you disable security walls. Possible solution: create a local webserver from python.</ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 12: 2-6 September</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
 - add functionality for tabular blast input

</ul></td>
         <td><ul></ul></td>
         <td><ul>This will avoid the time consuming local alignment that the xml blast output contains. local alignment will be done on the spot when needed (in duplication and alignment validations)</ul></td>
</tr>

<tr>
         <th colspan="4">Week 13: 9-13 September</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td>
<b>Suggested pencils down</b>
<ul>
<li>Started a list of things that have to be done:
https://docs.google.com/document/d/1dBPdSOY5x48G8ve-xU97oByNJYOAolXewsfx5FDnQoI/edit
<li> fixed: graph beautification, made CLI easier to used, covered most of the exceptions, added missing unit tests. 
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr>
         <th colspan="4">Week 12: 16-20 September</th>
</tr>
         <th colspan="4"><b>Continue fixing bugs from the list and add unit tests.</b></th>

<tr>
         <th colspan="4">Final: 23 September</th>
</tr>
<tr>
         <th colspan="4"><b>Pencils down.</b></th>
</tr>

</table>

