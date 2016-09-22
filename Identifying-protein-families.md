Pfam v. 28.0 (ftp://ftp.ebi.ac.uk/pub/databases/Pfam/releases/Pfam28.0/) and TIGRFAM v. 15.0 (ftp://ftp.jcvi.org/pub/data/TIGRFAMs/)
databases were downloaded and extracted.

`    wget -O data/Pfam-A.28.0.hmm.gz ftp://ftp.ebi.ac.uk/pub/databases/Pfam/releases/Pfam28.0/Pfam-A.hmm.gz
    wget -O data/TIGRFAM.15 ftp://ftp.jcvi.org/pub/data/TIGRFAMs/TIGRFAMs_15.0_HMM.tar.gz
    tar xvf data/TIGRFAM.15.hmm.tar.gz
    cat *.HMM | gzip -c > data/TIGRFAM.15.hmm.gz
    rm *.HMM
`