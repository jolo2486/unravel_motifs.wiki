# Information gathering
By: jolo2486  
Date: 20151216/15:30

We start off by gathering information to figure out exactly what is asked of us. We need to know a few things to continue.
* What are the regions before and after the translation start site named (5'UTR is the region before)?
* How do we get the first intron of a gene?
* Are we using the complete human genome of 66232 genes or should we only work with part of it and if so, what part?
* What tool should we use for gathering the genes and in what format?

As an answer to the last question I suggest [Ensembl's BioMart](http://www.ensembl.org/biomart/). Is the following query enough then?

[Query](http://www.ensembl.org/biomart/martview/739377de71b73a84dbdfd9baea6b2b07?VIRTUALSCHEMANAME=default&ATTRIBUTES=hsapiens_gene_ensembl.default.sequences.ensembl_gene_id|hsapiens_gene_ensembl.default.sequences.ensembl_transcript_id|hsapiens_gene_ensembl.default.sequences.5utr&FILTERS=&VISIBLEPANEL=attributepanel)

A suggestion is that we find what we need by digging through biomart by their website and then we find out how we get this via SQL instead. When we have answered the above questions and found exactly what gene data we need to get we figure out how to automate this using python. Everything should be reproducible from beginning to end.

# Preparing sequences
By: jolo2486  
Date: 20151216/17:50

While we figure out the information gathering part we also need to figure out exactly how we need to prepare the sequences for logo creation. As suggested we will use [Weblogo](http://weblogo.threeplusone.com/manual.html) to create the sequence logo. This is implemented in [Biopython](http://biopython.org/DIST/docs/tutorial/Tutorial.html) as the function weblogo(). However this function acts on a motif objects created using Bio.motifs. Maybe there's other ways of using weblogo from python. From the [weblogo web interface](http://weblogo.berkeley.edu/logo.cgi) it seems you start with an multiple sequence alignment in FASTA format. 
* Do we create an alignment from a selection of human genes?
* Do we use muscle or blast for this?

Experimenting with MUSCLE I tried aligning the 2449 sequences of [homo_sapiens_ch21.fa](https://github.com/jolo2486/unravel_motifs/blob/master/tests/homo_sapiens_ch21.fa) retrieved from querying [Ensembl's BioMart](http://www.ensembl.org/biomart/) with [this](http://www.ensembl.org/biomart/martview/739377de71b73a84dbdfd9baea6b2b07?VIRTUALSCHEMANAME=default&ATTRIBUTES=hsapiens_gene_ensembl.default.sequences.ensembl_gene_id|hsapiens_gene_ensembl.default.sequences.ensembl_transcript_id|hsapiens_gene_ensembl.default.sequences.5utr&FILTERS=hsapiens_gene_ensembl.default.filters.chromosome_name."21"&VISIBLEPANEL=resultspanel) . I let it run for 10 minutes getting to about 5% on one of the computers in csc computer halls. This seems to be taking a long time. This might be a lot quicker with blast.

# Preparing sequences
By: deepchocolate  
Date: 20151217/17:52

We figured out how to collect coding sequences including a number of nucleotides upstream from the start codon by querying [Ensembl's BioMart] with [this](http://www.ensembl.org/biomart/martview/29a03ea31a465e1e97715743e8faadc0?VIRTUALSCHEMANAME=default&ATTRIBUTES=hsapiens_gene_ensembl.default.sequences.ensembl_gene_id|hsapiens_gene_ensembl.default.sequences.start_position|hsapiens_gene_ensembl.default.sequences.end_position|hsapiens_gene_ensembl.default.sequences.coding|hsapiens_gene_ensembl.default.sequences.upstream_flank."10"&FILTERS=hsapiens_gene_ensembl.default.filters.chromosome_name."1"&VISIBLEPANEL=resultspanel)
Questions to consider:
* How many nucletides upstream should we use?
* How much of the human genome should be used?
* How to find the first intron (when such exists) in a gene.

# Preparing sequences
By: jolo2486  
Date: 20151218/11:05

### Answering some previous questions
* How much of the human genome should be used?    
As much as possible. We will aim at using all of it.
* How many nucleotides upstream/downstream of the start site should we use?  
About 15 nucleotides should suffice.
* How do we get the introns?  
We take the difference of unspliced transcript and exon sequences. Exon sequences include UTR:s so this should only leave introns. We achieve this by either writing a python script that actually work directly on the FASTA-files by deleting the exons from the unspliced transcripts (ineffective) or by getting the coordinates for all the exon start and ends and getting the first intron by querying biomart for the first intron using this information (probably more effective but we need to figure out how to do this).
* How do we align the sequences once we got them?  
After we have got the right sequences we need to cut out the parts we are interested in (i.e 15 nucleotides us/ds from start etc). A better way would be to include this in the query to biomart. Basicly, if we could just query biomart for:  
(1) 15 nucleotides upstream to 15 nucleotides downstream the start site of coding sequences.    
(2) 15 nucleotides upstream to 15 nucleotides downstream from the start of the first intron.     
Number 2 should obviously be done on each GENE and not on each transcript since we have several transcripts per gene. Once we have the prepared sequences ready (all of the same length, about 33 nucleotides) we can just put these in a FASTA-file and that would work as an alignment (e.g all start sites will be aligned since they all start after 10 nucleotides etc). There is therefore no need to use software such as CLUSTALW or MUSCLE.

# Using Git and sequence logos
By: deepchocolate  
Date: 20151219/15:15  

We spent some time figuring out how to use git properly and writing the following sequence of commands does the work:  
git add file(s)  
git commit -m "message"  
git push link to repository  

We continued and created our first sequence logo using genes in chromosome 1 of the human genome.

![Sequence logo of genes in chromosome 1 of the human genome](https://github.com/jolo2486/unravel_motifs/blob/master/results/2015-12-18/human_chromosome_1_genes_ATG_aligned.png)

For this logo we used 10 nucleotides up- and downstream of the start codon (ATG). The logo was generated in the flat file format where ATG was replaced with "---" (positions 0,1,2 on the x-axis) to increase the visibility of the other letters.

# Experimenting with sequences comparison
By: jolo2486  
Date: 20151222/21:06

I have added a few testfiles to /tests. We must figure out how the gene information in the files from Biomart is actually structured.  

The files ending with *part1.fa is constricted to Transcript ID:s (ENST00000008440, ENST00000072644) and the ones ending with *part2.fa is constricted to Gene ID:s (ENSG00000010072, ENSG00000058799). The purpose of these files is that they are short and quick to work with when trying to figure out how to filter out the introns from the genes (transcripts?). Again, the main idea is to try and build a script to extract introns from two (or more if needed) input files, one being the exon sequences that are to be subtracted from a file of (?).  

My hypothesis was that the files starting with exonseq* would contain just the exons and thus selecting (in a text editor) part (or all) of an exon and searching for this in the other files would reveal hits and one could from that draw conclusions of which files to use in the filter script. The unexpected (to me) result of this was that I got a lot of sequences in the exons that I did not find anywhere in the other files.  

The main questions we need to answer at the moment are:  
* When we are asked for the region before and after the first intron, are they referring (with intron) to a sequence per gene or per transcript (pre-mRNA)?  
* What attributes should we give biomart to get one gene/transcript that includes exons and what attributes should we give it to retrieve exactly those exons?

The answer to the first of these two might be that it doesn't matter. Since we are looking at the part before the first intron we are always looking at the end of the first exon no matter if we are doing it per gene or per transcript (we just get a lot of duplicates). The problem with this is when we are looking at the part after the end of the intron. If we do this per transcript we should get different sequences since the exon directly after the first intron might not be used in some transcripts.

This all again boils down to interpreting the question and figureing out what definitions of gene/transcript/intron/exon/etc.. that is used in the course and at Biomart.

# Experimenting with sequences comparison
By: jolo2486  
Date: 20151223/00:34

The last issue might awkwardly have been due to linebreaks being in the search queries (copied from exons) that wasn't in the same place in the transcripts and therefore did not generate hits.

# Retrieving introns
By: jolo2486  
Date: 20151223/00:36

Suggested method for retrieval of introns. We need to test this with a small part of the genome to test speed as it might be very ineffective with the whole genome. Just using coordinates would still be better but it is tedious getting to know biomart well enough for this.  
Using unspliced gene, exon sequences and biopython:  

* Fetch each gene sequence as a string (using record.seq)
* Split this string using a re object with all exons with the gene id of the gene.

The re object should match exon1 OR exon2 OR exon3 OR... . This way we should get a list with the introns in the right order of appearance in the gene. It should therefore be easy enough to check for the first one in the non empty lists. In doing this we should also (preferably when using re in the split) include up to 15 chars of any kind before and after each intron.

# Retrieving introns
By: jolo2486  
Date: 20151223/17:10

I wrote a program [intronfilter.py](https://github.com/jolo2486/unravel_motifs/blob/master/bin/intronfilter.py) that is supposed to just print out start and end positions of all exons in a gene. To test this we use two short example files ([exons_2Gid.fa](https://github.com/jolo2486/unravel_motifs/blob/master/tests/exons_2Gid.fa), [genes_2Gid.fa](https://github.com/jolo2486/unravel_motifs/blob/master/tests/genes_2Gid.fa)) containing two example genes and the exons with respective gene id.

Running the script like such: ./intronfilter gene_2Gid.fa exons_2Gid.fa

One would expect to only get start and end positions but most of the exons are not even found within the gene. This might again just be due to faulty code or it might be that we should use the transcripts instead of the genes.

# Formatting sequences for logo creation  
By: deepchocolate  
Date: 20151227/18:21  

I wrote a Python program [cutseq.py](https://github.com/jolo2486/unravel_motifs/blob/master/bin/cutseq.py) that takes a number sequences as input (from files or stdin) and outputs one subsequence of desired length per input sequence. For the purpose of creating sequence logo it is useful to be able to omit certain nucleotide sequence such as "ATG" when creating a logo where sequence are aligned on such a site. This is due to that the frequency of that sequence is so high that it becomes difficult to interpret the logo.

As an example the file [homo_sapiens_ch1_genes_upstream15.fa](https://github.com/jolo2486/unravel_motifs/blob/master/tests/homo_sapiens_ch1_genes_upstream15.fa) contains 42 nucleotide gene sequences from human chromosome 1 including 15 nucleotides upstream of the start codon. The output from running...  
./cutseq.py -n ATG -p 16 -l 33 -r -o ../tests/hs_ch1_sequences.fa ../tests/homo_sapiens_ch1_genes_upstream15.fa  
OR  
./cutseq.py -n ATG -p 16 -s 1 -e 33 -r -o ../tests/hs_ch1_sequences.fa ../tests/homo_sapiens_ch1_genes_upstream15.fa  
...is found in [hs_ch1_sequences.fa](https://github.com/jolo2486/unravel_motifs/blob/master/tests/hs_ch1_sequences.fa) where the start codon "ATG" has been replaced with "---". Option -l specifies in this case that the length to cut is 33 (from the first nucleotide) and that ATG (given by -n) starts at position 16 (given by -p). Option -r generates a report of how many sequences that were included as some might be erroneous or shorter than the desired length. Note that if another sequence than ATG resides at position 16, it will not be replaced by "---".

Questions to consider:  
- Should this program also be able to create the sequence logo or is that better to handle separately?
- Currently the -p option (position of sequence to omit) is not relative to options -s and -e that enables you to specify start and and end of the sequence to extract. Specifying -p as relative to -s might be preferable, eg if -s is 3 and -p is 10 then the sequence to omit starts at 13 and not 10.

# Retrieving introns continued
By: deepchocolate  
Date: 20151230/23:37

To provide a view of how sequences are provided by Ensembl BioMart the unspliced gene with identifier ENSG00000132128 was downloaded together with its transcripts, exons and UTRs. [One program] (https://github.com/jolo2486/unravel_motifs/blob/master/bin/align.py) was written to align sequences using a string search in python using each subsequence. Introns were then defined as the complement to the union of all exons. The result can be viewed in [plain text](https://github.com/jolo2486/unravel_motifs/blob/master/results/2015-12-30/str_alignment.txt) and as a [FASTA formatted file] (https://github.com/jolo2486/unravel_motifs/blob/master/results/2015-12-30/str_alignment.fa) that can be opened in a program such as seaview. Note that a few transcripts were excluded and as exons were included by their transcript identifier, all exons were not included and thus a few introns were missed.

[The second program] (https://github.com/jolo2486/unravel_motifs/blob/master/bin/complement.py) took the unspliced gene and its exons and instead used the exon positions available in BioMart. This result is available in a [FASTA file] (https://github.com/jolo2486/unravel_motifs/blob/master/results/2015-12-30/coord_alignment.fa) and is in line with the result above, but in this case all exons were included. 12 exon regions were found on the gene giving 11 introns.

# Logo creation
By: jolo2486   
Date: 20160102/23:18  

I added a python script [createlogo.py](https://github.com/jolo2486/unravel_motifs/blob/master/bin/createlogo.py) for logo creation that uses the Berkeley weblogo system. It reads one or several alignment file(s) in flat format (i.e the sequences (of the same length) listed on each line in a plain text file without names) and outputs a sequence logo in png format.

# Finishing up, and the report
By: jolo2486   
Date: 20160105/17:20

After having worked together all weekend we only have some finishing touches to add. As we are short of time we decided to skip the idea of producing a completely reproducible report. We have instead settled with adding a runscript named [run.sh](https://github.com/jolo2486/unravel_motifs/blob/master/bin/run.sh). Having downloaded the three fasta files of gene data (Queries found [here](https://github.com/jolo2486/unravel_motifs/blob/master/data/human_genome_biomart_sequence_links.txt), changed the variables in the scipt to match the three fasta files and run this script from bin, it will produce the logos.

I am also almost finished with the report, left to add are details about the processing of the sequences and brief conclusions about two of the logos.

# Finishing up, runfile  
By: jolo2486   
Date: 20160111/15:16  

I just finished up some touches to the [runfile](https://github.com/jolo2486/unravel_motifs/blob/master/bin/run.sh). This should now be working if you follow the instructions on the main wiki-page (also included in run.sh).
Andreas will finish up the last touches to the report.

