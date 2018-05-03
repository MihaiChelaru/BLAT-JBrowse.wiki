# JBrowse Installation

## Installing JBrowse

Download the .zip folder from this repo with JBrowse 1.13.1, and unzip it in your root HTML directory (e.g. /var/www/html/). Be sure to check and update the `pathToJBrowse` variable in webBlat.c and recompile it by running the command `make` at the command line while in the `webBlat` folder, especially if you downloaded and installed a different version of JBrowse from either the website or their GitHub repository. 

Run `./setup.sh` in the main JBrowse folder to install, making sure that all Perl dependencies install correctly. Navigate to [localhost/jbrowse/jbrowse-1.13.1-release/index.html?data=sample_data/json/volvox](localhost/jbrowse/jbrowse-1.13.1-release/index.html?data=sample_data/json/volvox), modifying the path depending on the real folder names in the root HTML directory as needed, to ensure that the sample data works before proceeding.

## Uploading a reference genome

To upload a reference genome, use the E. coli example fasta provided, or your reference sequence of choice in fasta format. Run the following command to set up the data: `perl bin/prepare-refseqs.pl --fasta <path/to/reference.fa>` in order to have JBrowse automatically configure the reference sequence. Then navigate to [localhost/jbrowse/jbrowse-1.13.1-release/](localhost/jbrowse/jbrowse-1.13.1-release/) to see the results. 

If need be, modify the `pathToJBrowse` variable in `webBlat.c` and recompile within the folder, recopying it to your `cgi-bin` folder whenever necessary. 

## Uploading annotation tracks

To upload custom annotation tracks, use the following command if they are in GFF, GTF, FA, or GTK format. For other formats or for configuring tracks directly from databases via SQL queries, see the [JBrowse Configuration Guide](http://gmod.org/wiki/JBrowse_Configuration_Guide#Formatting_Feature_Data).

`perl bin/flatfile-to-json.pl --gff <annotation_file.gff> --tracklabel <annotation_label>`

The custom annotation should automatically be added to the list of tracks when looking at JBrowse. Once fully installed and set up, and provided the necessary changes are made to the `webBlat.c` source file to specify the JBrowse directory location and reference sequence folder, the two should work just fine, and clicking the JBrowse link should open a JBrowse instance right in the browser with a custom track called "Hits" that shows the webBlat result.

![JBrowse Link from BLAT](https://i.imgur.com/YmlDsEF.jpg)

![Custom Hits Annotation Track](https://i.imgur.com/Y8wAZBy.jpg)
