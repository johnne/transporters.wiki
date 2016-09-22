Databases such as Pfam, Tigrfam and COG contain information on a wide variety of protein families and some of these families are involved with transport of molecules across cell membranes. Here we'll access these databases and use regular expressions to identify the families of interest. 

The regular expression is:

    regexp="transport|efflux|uptake|symport|antiport|import|permease|phosphotransferase|export|solute[- ]binding|secretory|secretion|ton|sud"

with  databases were screened for protein families related to transport in cells. 
The first step is data collection and identification using regular expressions. The second step merges protein families based on the annotation of
all reviewed entries in [Uniprot](http://www.uniprot.org). That is, if several protein families are annotated on the same protein they are merged into a group.
Some very broad families that linked to a lot of other families (e.g. the [PF00005](http://pfam.xfam.org/family/PF00005) ABC-transporter family) 
were ignored (see the --edgecount flag for [merge_annotations.py](scripts/merge_annotations.py)) to avoid too large groups.

# Download and extract the Pfam and Tigrfam databases
    wget -O data/Pfam-A.gz ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.gz
    wget -O data/TIGRFAM.tar.gz ftp://ftp.jcvi.org/pub/data/TIGRFAMs/TIGRFAMs_15.0_HMM.tar.gz
    tar xvf data/TIGRFAM.tar.gz
    cat *.HMM | gzip -c > data/TIGRFAM.gz
    rm TIGR*.HMM

# Access the COG database  
The COG database was accessed directly using [print_cog_db.py](https://github.com/johnne/transporters/blob/master/scripts/print_cog_db.py). 

