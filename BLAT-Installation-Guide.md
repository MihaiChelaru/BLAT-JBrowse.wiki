# BLAT Installation

## Setting up for Windows 10 Users

You will need a Linux-like environment, so go to the Windows 10 app store and download Ubuntu. Open it and let it install for a while, then once it's done, set up a user account and type in the following to create a folder on your desktop called "unix" that you can access from inside the Ubuntu terminal:

`mkdir -p '/mnt/c/Users/<yourwindowsusernamehere>/Desktop/unix'`

Then type this command to create a link to that folder in your home directory:

`ln -s  '/mnt/c/Users/<yourwindowsusernamehere>/Desktop/unix' ~/unix`

Once that's done, copy the blatSrc35 folder into the unix directory and follow the instructions in the README file to install.

For the MACHTYPE, you might want to refer to the first answer [in this StackOverflow post](https://stackoverflow.com/questions/12317382/missing-machtype-in-makefile).

TL;DR: use the command `export MACHTYPE=x86_64` if on a Windows computer, or whatever other value if on a Linux machine depending on the Linux distribution being used. This is important if you wish to compile webBlat because otherwise it will not be able to find jkOwnLib.a.

To add executables like BLAT to the system PATH, check out [this StackOverflow post](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix).

## Configuring webBlat

Once installed, copy the webBlat executable (the file named `webBlat` with no extension) and the webBlat.cfg file to your cgi-bin directory. If this is being run on a Windows 10 machine with Ubuntu and Apache 2, the default folder is not ideally located relative to the HTML root directory. You will need to change it so that cgi-bin is inside the root HTML directory (e.g. /var/www/html/cgi-bin/). 

Create a folder called trash in the root HTML directory. This is where webBlat will store the results of queries, and can be cleared out periodically if users make many queries. 

To start the webBlat server, you will need to modify the webBlat.cfg file in the line with gfServer to point to the correct directory where a .2bit file of the reference genome of your choice is located. You can use the command `faToTwoBit <source(s).fa> <output.2bit>` to convert the provided E. coli genome fasta to .2bit format. 

Also modify the server name and port if necessary to match whatever domain you have set up. There may be additional steps required if hosting your own website, as these steps were tested on a local machine with `localhost`.

## Running webBlat

To run an instance of webBlat, navigate to the directory that contains the .2bit reference file and run the `gfServer` command. You may need to also start the Apache 2 service if you are using it to host the site using `sudo service apache2 start`.

Run the following, being sure to replace anything after `start` with the appropriate information from the `webBlat.cfg` file:
`gfServer start localhost 17779 ecoli.2bit`

Now the server should be up and running and you should be able to navigate to yourhost/webBlat to see the interface. Now see the guide on setting up JBrowse to get that running as well.

### Resources:
[UCSC Genome Browser FAQ](genome.ucsc.edu/FAQ/FAQblat)
[Human GUI BLAT](genome.ucsc.edu/cgi-bin/hgBlat)
[Kent Informatics (BLAT Author)](www.kentinformatics.com/)
[Human BLAT Source Code](users.soe.ucsc.edu/~kent/src/)