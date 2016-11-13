Databases such as Pfam, Tigrfam and COG contain information on a wide variety of protein families and some of these families are involved with transport of molecules across cell membranes. Here we'll access these databases and use regular expressions to identify the families of interest. 

The regular expression is:

    regexp="transport|efflux|uptake|symport|antiport|import|permease|phosphotransferase|export|solute[- ]binding|secretory|secretion|ton|sud"

# Download and extract the Pfam and Tigrfam databases
    curl ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.gz > data/Pfam-A.gz
    curl ftp://ftp.jcvi.org/pub/data/TIGRFAMs/TIGRFAMs_15.0_HMM.tar.gz > data/Tigrfam.tar.gz
    tar xvf data/Tigrfam.tar.gz
    cat *.HMM | gzip -c > data/Tigrfam.gz
    rm TIGR*.HMM

The downloaded data can be printed in a more light-weight form suitable for `grep` by using the [print_hmm_db.py](https://github.com/johnne/transporters/blob/master/scripts/print_hmm_db.py) script:

    python scripts/print_hmm_db.py data/Pfam-A.gz
    python scripts/print_hmm_db.py data/Tigrfam.gz

Find protein families using the regular expression:

    python scripts/print_hmm_db.py data/Pfam-A.gz | egrep "$regexp" > data/regexp-match_Pfam.tab
    python scripts/print_hmm_db.py data/TIGRFAM.gz | egrep "$regexp" > data/regexp-match_Tigrfam.tab

# Access the COG database  
The COG database can be accessed directly using [print_cog_db.py](https://github.com/johnne/transporters/blob/master/scripts/print_cog_db.py). 

    python scripts/print_cog_db.py | egrep "$regexp" > data/regexp-match_COG.tab


***

See [Merging protein families](Merging-protein-families) on how to use these files to merge families based on co-occurrence.