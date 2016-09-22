Here, the Pfam, Tigrfam and COG databases were screened for protein families related to transport in cells. 
The first step is data collection and identification using regular expressions. The second step merges protein families based on the annotation of
all reviewed entries in [Uniprot](http://www.uniprot.org). That is, if several protein families are annotated on the same protein they are merged into a group.
Some very broad families that linked to a lot of other families (e.g. the [PF00005](http://pfam.xfam.org/family/PF00005) ABC-transporter family) 
were ignored (see the --edgecount flag for [merge_annotations.py](scripts/merge_annotations.py)) to avoid too large groups.

This first merging of families into "Transport groups" was refined using operon predictions from [OperonDB](http://operondb.cbcb.umd.edu/cgi-bin/operondb/operons.cgi).
If transporter families were found to occupy the same predicted operon, the were further merged.
