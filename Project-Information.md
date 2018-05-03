## Project Overview

BLAT tool is similar to BLAST, but much faster because it looks for higher sequence similarity and has the entire genome stored in memory. Small amount of RAM used.

### Advantages over BLAST:

Submit a long list of queries in FASTA format, useful if people have sequences from genotype-by-sequencing common in plant research
Much faster than BLAST

"Blat is commonly used to look up the location of a sequence in the genome or determine the exon structure of an mRNA, but expert users can run large batch jobs and make internal parameter sensitivity changes by installing command line Blat on their own Linux server."

### How we will apply BLAT to the problem:

We will use the existing BLAT code developed by Jim Kent to index a genome assembly, and then users will be able to use it to quickly align sequences to the genome and find out where they reside. The BLAT tool will interface with the JBrowse program, which is the a genome browser that will allow users to visualize where on the chromosome their sequences are located, similar to how the UCSC Genome Browser works for model organisms.