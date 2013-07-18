Some bugs and TODOs:
* issues from github
* type argument is not used when you skip blast
* replace RinRuby with smth more performant
* profiling (find the most time consuming code parts and optimize them)
* code re-factoring: to_i when unnecessary, hardcoded thresholds, wilcox warnings appear in the console, filenames, duplicated code in blastQuery, namings (objects/lengths)
* 2d clusterization not used
* one old bug in brasy 15th query
* label test -> automated testing
* test old versions of honey bee
* perfect matched hits may be removed from the statistics
* blast agains swissprot & uniprot (at the moment I use nr)
* blastx: correct length validation (divide length by 3) and duplications
* Y: How about trying a series of cutoffs (in terms of number of hits (e.g. 10, 20, 30, 50, 100) , and/or evalue (e-50, e-20, e-10) ... and seeing where you get a smaller number of false positives? 
* Y: I think you should filter the "exact" hits based on %identify and %coverage (maybe both >=98%)