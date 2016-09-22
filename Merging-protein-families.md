In this section are descriptions on how to merge protein families based on co-occurrence on annotated genes and in gene operons.

First store all identified protein families from [previous steps](Identifying-protein-families) in a variable for easy use with `grep`:

    transporter_families=`cut -f1 data/regexp_match_*.tab | tr '\n' '|' | sed 's/|$//g'`

# Download Uniprot cross-reference table
1. Use [this Uniprot cross-reference table](http://www.uniprot.org/uniprot/?query=*&fil=reviewed%3Ayes) to obtain information on protein family annotations for **reviewed** entries. 
2. Click the 'Columns' button above the results and make sure to check the 'eggNOG' (under 'Phylogenomic') and 'Pfam' and 'TIGRFAMs' (under 'Family and domain') boxes. Then click 'Save'.
3. Then click the 'Download' button above the results to download all entries.

[See here](https://github.com/johnne/transporters/blob/master/data/uniprot.cross_ref.tab) for the final result (based on the 2015_11 Uniprot version).

Extract entries with previously identified protein families:

    egrep "$transporter_families" data/uniprot.cross_ref.tab > data/uniprot.cross_ref.regexp_match.tab

# Protein family correlations
A [correlation matrix](data/families.corr.tab) for all transport-related protein families (COG, PFAM and TIGRFAM) identified in a time-series of 
37 surface water samples collected from March to December in 2012 at the Linnaeus Microbial Observatory (LMO), 10 km east of Öland, in the central Baltic Sea. [Hugerth et al. 2015](http://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0834-7)



# Using operon predictions
