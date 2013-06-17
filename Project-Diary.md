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
         <th colspan="4" align = "left">
<b>Project progress:</b>
<ul>
<li><b>Monday: </b>Download sequence via http get with NCBI E-utilities. Created structures for sequences. Split code into multiple source files. Installed bio-blastxmlparser.
<li><b>Tuesday: ...</b>
<li><b>Wednesday: ...</b>
<li><b>Thursday: ...</b>
<li><b>Friday: ...</b>
</ul>
         </th>
</tr>

<tr>
         <th colspan="4">Week 2: 24-28 June</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td>
<b>VALIDATION 1:</b> Length validation
<ul>
<li> Test the length validation on the input dataset
<li> Try Anurag's suggestion: clustering by start end end alignment offsets
<li> Provide relevant YAML output
<li> Try & Test & Write Documentation

</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr>
         <th colspan="4">Week 3: 1-5 July</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li>Start with multiple alignment (ClustalW or Mafft linsi)
<li>Compare MA algorithms on the dataset
<li>Try & Test & Write Documentation
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr>
         <th colspan="4">Week 4: 8-12 July</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li>Continue with multiple alignment
<li>Build the PSWM/HMM statistical model
<li>Try & Test & Write Documentation

</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr>
         <th colspan="4">Week 5: 15-19 July</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li><b>VALIDATION 2</b>: gaps detection in the predicted sequences
<li>Provide relevant output score for the prediction
<li>Provide YAML output
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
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
<li><b>VALIDATION 2</b>: extra regions detection in the predicted sequences
<li>Provide relevant output score for the prediction
<li>Provide YAML output
<li>Try & Test & Write Documentation
<li><b>Prepare the midterm report</b>
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 8: 5-9 August</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li><b>VALIDATION 3</b>: Find critical regions in the predicted gene (by alignment to the statistical model)
<li>Provide YAML output
<li>Try & Test & Write Documentation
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
<li> Continue with <b>VALIDATION 3</b>
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 10: 19-23 August</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><b>Deliverable 1</b><ul>
<li>Extend the tool to accept prediction in GFF3 and FASTA format
<li>Perform BLAST searching for each sequence type (gene/protein) from the Ruby application (use BioRuby's BLAST wrapper )
<li>Setup BLAST databases
<li>Create new input test data sets
<li>Try & Test & Write Documentation
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 11: 26-30 August</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li>Continue with BLAST
<li>Automatically adjust BLAST parameters
<li>Try & Test & Write Documentation
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>


<tr>
         <th colspan="4">Week 12: 2-6 September</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td><ul>
<li> Add functionality for using new reference databases specified by the user
<li> Add online tutorials, packaging as a RubyGem
<li> Try & Test & Write Documentation

</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr>
         <th colspan="4">Week 13: 9-13 September</th>
</tr>
<tr>
         <td><ul></ul></td>
         <td>
<b>Suggested pencils down</b>
<ul>
<li>Testing & Documentation
</ul></td>
         <td><ul></ul></td>
         <td><ul></ul></td>
</tr>

<tr>
         <th colspan="4">Week 12: 16-20 September</th>
</tr>
         <th colspan="4"><b>Code review.</b></th>

<tr>
         <th colspan="4">Final: 23 September</th>
</tr>
<tr>
         <th colspan="4"><b>Pencils down.</b></th>
</tr>

</table>

