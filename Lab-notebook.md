# Information gathering
Date: 20151216

We start off by gathering information to figure out exactly what is asked of us. We need to know a few things to continue.
* What are the regions before and after the translation start site named (5'UTR is the region before)?
* How do we get the first intron of a gene?
* Are we using the complete human genome of 66232 genes or should we only work with part of it and if so, what part?
* What tool should we use for gathering the genes and in what format?

As an answer to the last question I suggest [Ensembl's BioMart](http://www.ensembl.org/biomart/). Is the following query enough then?

[Query](http://www.ensembl.org/biomart/martview/739377de71b73a84dbdfd9baea6b2b07?VIRTUALSCHEMANAME=default&ATTRIBUTES=hsapiens_gene_ensembl.default.sequences.ensembl_gene_id|hsapiens_gene_ensembl.default.sequences.ensembl_transcript_id|hsapiens_gene_ensembl.default.sequences.5utr&FILTERS=&VISIBLEPANEL=attributepanel)

A suggestion is that we find what we need by digging through biomart by their website and then we find out how we get this via SQL instead. When we have answered the above questions and found exactly what gene data we need to get we figure out how to automate this using python. Everything should be reproducible from beginning to end.
