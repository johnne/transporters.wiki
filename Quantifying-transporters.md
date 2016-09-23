To use your transporters definitions for quantification you will need the following:  
* A transporter definitions file ([example](https://github.com/johnne/transporters/blob/master/data/transporters.merged.refined.tab))
* Abundance values for genes in your dataset ([example](https://github.com/johnne/transporters/blob/master/examples/coverage.tab))  
* Protein family annotations for the genes in your dataset ([example](https://github.com/johnne/transporters/blob/master/examples/annotations.tab))

Run the script to calculate transporter abundance in your data

    python scripts/calculate_transporter_abundance.py -t data/transporters.merged.refined.tab -c examples/coverage.tab -a examples/annotations.tab -v -o examples/transporter_coverage.tab --orftable examples/orf2trans.tab

The transporters are made up of groups of protein families and each protein family is quantified by summing the coverage values for all ORFs annotated with the family. A representative protein family is then chosen from the transporter group and acts as a proxy for the coverage of the transporter. By default the protein family with the highest average across the samples in the coverage file is chosen as a representative but you have the option to select the one with the highest maximum value instead by running the script with `--method max`.

In the example above, the flag `--orftable` is used to write a file with ORF -> transporter mappings. This type of file can later be used with [find_transporter_neighbors.py](https://github.com/johnne/transporters/blob/scripts/find_transporter_neighbors.py) to analyze the genes that are adjacent to transporters on contigs in an assembly. See [Identify neighbors](Identifying-neighbors).