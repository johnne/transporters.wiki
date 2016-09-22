To identify neighboring genes for transporters in an assembly you will need:  
* A file in bed-style format detailing contigs and genes in your assembly ([example](https://github.com/johnne/transporters/blob/master/examples/bed.tab))  
* A file with transporter annotations for genes in the assembly ([example](https://github.com/johnne/transporters/blob/master/examples/orf2trans.tab))
* Protein family annotations for genes in the assembly ([example](https://github.com/johnne/transporters/blob/master/examples/annotations.tab))

Run the script to locate and summarize annotations for transporter neighbors

    python scripts/find_transporter_neighbors.py -b examples/bed.tab -t examples/orf2trans.tab -a examples/annotations.tab -v