Welcome to the transporters wiki!

Transporters can consist of several subunits (e.g. the [ABC-transporter](https://en.wikipedia.org/wiki/ATP-binding_cassette_transporter)), each of which may belong to a different protein family. Therefore it can be difficult to know what family to use when analyzing transporters in annotated datasets. In addition, choosing a protein family database (e.g. COG, Pfam, Tigrfam) can also be tricky since there is a certain amount of unique and redundant information in the defined protein families. 

This repository aims to alleviate these problems by identifying protein families of interest in multiple databases and then grouping these families based on their annotated co-occurrence in protein coding genes and gene operons, thus creating groups of protein families that belong to the same transporter. A manually curated transporter group definition file is stored [here](https://github.com/johnne/transporters/blob/master/data/transporters.merged.refined.tab) where changes can easily be tracked or the file be forked by other users.

Scripts for quantifying the defined transporter 'groups' are also included as are various other miscellaneous tools such as analysis of transporter gene neighbors in assemblies.

To identify and group protein families by transporter see:  
[1. Identify protein families](1. Identifying-protein-families)  
[2. Clustering protein families](2. Clustering-protein-families)

To use the transport definitions for your dataset see:  
- [Quantifying transporters](Quantifying-transporters)  
- [Identifying transporter neighboring genes](Identify-neighbors)