In this section are descriptions on how to merge protein families based on co-occurrence on annotated genes and in gene operons.

First store all identified protein families from [previous steps](Identifying-protein-families) in a variable for easy use with `grep`:

    transporter_families=`cut -f1 data/regexp_match_*.tab | tr '\n' '|' | sed 's/|$//g'`

# Uniprot cross-reference table
1. Use [this Uniprot cross-reference table](http://www.uniprot.org/uniprot/?query=*&fil=reviewed%3Ayes) to obtain information on protein family annotations for **reviewed** entries. 
2. Click the 'Columns' button above the results and make sure to check the 'eggNOG' (under 'Phylogenomic') and 'Pfam' and 'TIGRFAMs' (under 'Family and domain') boxes. Then click 'Save'.
3. Then click the 'Download' button above the results to download all entries.

[See here](https://github.com/johnne/transporters/blob/master/data/uniprot.cross_ref.tab) for the final result (based on the 2015_11 Uniprot version).

Extract entries with previously identified protein families:

    egrep "$transporter_families" data/uniprot.cross_ref.tab > data/uniprot.cross_ref.regexp_match.tab

Now we're ready to merge protein family annotations based on the cross-reference table. For this we will use the [merge_annotations.py](https://github.com/johnne/transporters/blob/master/scripts/merge_annotations.py) script. Some broadly defined protein families (like [PF00005](http://pfam.xfam.org/family/PF00005)) can cause too many protein families to be merged into a single group. To avoid this, the script has the `--edgecount` flag which will only allow a certain number of outgoing edges from a protein family to other families. All protein families with a higher number of outgoing edges will be ignored by the script (and printed to stderr together with the number of outgoing edges). The default value is 6.

    python scripts/merge_annotations.py -i data/uniprot.cross_ref.regexp_match.tab 

# Protein family correlations
A [correlation matrix](data/families.corr.tab) for all transport-related protein families (COG, PFAM and TIGRFAM) was also produced based on data from 37 samples collected from March to December in 2012 at the Linnaeus Microbial Observatory (LMO), 10 km east of Öland, in the central Baltic Sea ([Hugerth et al. 2015](http://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0834-7)).  

This table can be used to further restrict the merging of protein families by only allowing it for families with a high enough correlation (modified using the `--corrmin` flag). This does not affect the grouping of families with missing correlation values.

    python scripts/merge_annotations.py -i data/uniprot.cross_ref.regexp_match.tab -c data/families.corr.tab --corrmin 0.5

# Operon predictions
[OperonDB](http://operondb.cbcb.umd.edu/cgi-bin/operondb/operons.cgi) is a database for predicted sets of co-transcribed genes, so called **operons**. The full set of predicted operons can be downloaded from their [FTP server](ftp://ftp.cbcb.umd.edu/pub/data/operondb/).

    curl ftp://ftp.cbcb.umd.edu/pub/data/operondb/operon_predictions.tgz > data/operon_predictions.tgz
    tar xvf data/operon_predictions.tgz
    cat prediction/*.operons | gzip > data/operons.gz
    rm -r prediction data/operon_predictions.tgz

These operon predictions contain protein GI numbers. To convert GI numbers to protein families you will first need a table mapping UniProt accessions to NCBI GI numbers.  
First create a file containing the ids to map:

    cut -f1 data/uniprot.cross_ref.regexp_match.tab > data/uniprot.cross_ref.regexp_match.ids

Next, go to http://www.uniprot.org/uploadlists/ and upload the [uniprot.cross_ref.regexp_match.ids](https://github.com/johnne/transporters/blob/master/data/uniprot.cross_ref.regexp_match.ids) file.  
Choose to map From 'UniProktKB AC/ID' To 'GI number' and download the resulting [mapping table](https://github.com/johnne/transporters/blob/master/data/uniprot.AC2GI.tab).

Now GI numbers in the operon predictions can be converted to protein families:

    python scripts/gene_operons_to_fams.py -g data/uniprot.AC2GI.tab -f data/uniprot.cross_ref.regexp_match.tab -o data/operons.gz > data/operons.cross_ref.tab

The resulting file [operons.cross_ref.tab](https://github.com/johnne/transporters/blob/master/data/operons.cross_ref.tab) can be used with the [merge_annotations.py](https://github.com/johnne/transporters/blob/master/scripts/merge_annotations.py) script as shown previously using the Uniprot cross-reference table:

    python scripts/merge_annotations.py -i data/operons.cross_ref.tab 2>/dev/null

# Combining Uniprot and OperonDB cross-references
## The direct approach
Here we treat both the Uniprot and OperonDB cross-references equally and simply concatenate the input files:

    python scripts/merge_annotations.py -i <(cat data/uniprot.cross_ref.regexp_match.tab data/operons.cross_ref.tab) -f <(cut -f1 data/regexp-match_*) 2>/dev/null

Note that with the `-f` flag we are limiting the protein families to those identified in the COG, Pfam and Tigrfam databases.

## The indirect approach
Here, we rely primarily on the Uniprot cross-reference table to define [transporter groups](https://github.com/johnne/transporters/blob/master/data/transporters.merged.tab) from the protein families. 

    python scripts/merge_annotations.py -i data/uniprot.cross_ref.regexp_match.tab -f <(cut -f1 data/regexp-match_*) -c data/families.corr.tab >data/transporters.merged.tab 2>/dev/null

The OperonDB predictions are then used with the defined transporter groups to generate a predicted set of co-transcribed transporters (as opposed to co-transcribed genes):

    python scripts/fam2trans_crossref.py -t data/transporters.merged.tab -f data/operons.cross_ref.tab > data/operons.cross_ref.transp.tab

Store transporters predicted within and outside of operons separately:

    operon_trans=`egrep -o "T[0-9]+" data/operons.cross_ref.transp.tab | sort -u | tr '\n' '|' | sed 's/|$//g'`
    remain_trans=`cut -f1 data/transporters.merged.tab | egrep -w -v $operon_trans`

Then add remaining transporters to the operon transporter cross ref

    for t in $remain_trans ; do echo -e "1\t$t"; done >> data/operons.cross_ref.transp.tab

As for the protein families, a [correlation matrix for transporters](https://github.com/johnne/transporters/blob/master/data/transporters.corr.tab) in the same time-series ([Hugerth et al 2015](http://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0834-7))
was calculated and used together with operon predictions to further merge transporters, however using a higher correlation coefficient cutoff of 0.9:

        python scripts/merge_annotations.py -i data/operons.cross_ref.transp.tab --corrmin 0.9 -c data/transporters.corr.tab | sed 's/^T/Tr/g' > data/operons.cross_ref.transp.merged.tab 2>/dev/null

Finally, translate merged transporter back to individual families:
    
    python scripts/trans2fam.py -t data/transporters.merged.tab -r data/operons.cross_ref.transp.merged.tab > data/transporters.merged.refined.tab

The resulting file [transporters.merged.refined.tab](https://github.com/johnne/transporters/blob/master/data/transporters.merged.refined.tab) has been manually curated. Check the [version history](https://github.com/johnne/transporters/commits/master/data/transporters.merged.refined.tab) for the file to see details.