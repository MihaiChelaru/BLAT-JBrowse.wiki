## Project Overview

BLAT tool is similar to BLAST, but much faster because it looks for higher sequence similarity and has the entire genome stored in memory. Small amount of RAM used.

### Advantages over BLAST:

Submit a long list of queries in FASTA format, useful if people have sequences from genotype-by-sequencing common in plant research
Much faster than BLAST

"Blat is commonly used to look up the location of a sequence in the genome or determine the exon structure of an mRNA, but expert users can run large batch jobs and make internal parameter sensitivity changes by installing command line Blat on their own Linux server."

### How we will apply BLAT to the problem:

We will use the existing BLAT code developed by Jim Kent to index a genome assembly, and then users will be able to use it to quickly align sequences to the genome and find out where they reside. The BLAT tool will interface with the JBrowse program, which is the a genome browser that will allow users to visualize where on the chromosome their sequences are located, similar to how the UCSC Genome Browser works for model organisms.

### Installation:

To install the command line version of BLAT, download the latest source code from [the source code.](https://users.soe.ucsc.edu/~kent/src/). Look for the file called blatSrc35.zip, or whatever number is the latest one. 

You will need a Linux-like environment, so go to the Windows 10 app store and download Ubuntu. Open it and let it install for a while, then once it's done, set up a user account and type in the following to create a folder on your desktop called "unix" that you can access from inside the Ubuntu terminal:

`mkdir -p '/mnt/c/Users/<yourwindowsusernamehere>/Desktop/unix'`

Then type this command to create a link to that folder in your home directory:

`ln -s  '/mnt/c/Users/<yourwindowsusernamehere>/Desktop/unix' ~/unix`

Once that's done, unzip the blatSrc35.zip folder into the unix directory and follow the instructions in the README file to install. 

For the MACHTYPE, you might want to refer to the first answer [in this StackOverflow post](https://stackoverflow.com/questions/12317382/missing-machtype-in-makefile).

For adding to your PATH, check out [this post](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix).

### Resources:
[UCSC Genome Browser FAQ](genome.ucsc.edu/FAQ/FAQblat)
[Human GUI BLAT](genome.ucsc.edu/cgi-bin/hgBlat)
[Kent Informatics (BLAT Author)](www.kentinformatics.com/)
[Human BLAT Source Code](users.soe.ucsc.edu/~kent/src/)