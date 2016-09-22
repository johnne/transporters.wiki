To use your transporters definitions for quantification you will need the following:  
* A transporter definitions file ([example](https://github.com/johnne/transporters/blob/master/data/transporters.merged.refined.tab))
* Abundance values for genes in your dataset ([example](https://github.com/johnne/transporters/blob/master/examples/coverage.tab))  
* Protein family annotations for the genes in your dataset ([example](https://github.com/johnne/transporters/blob/master/examples/annotations.tab))

Run the script to calculate transporter abundance in your data

    python scripts/calculate_transporter_abundance.py -t data/transporters.merged.refined.tab -c examples/coverage.tab -a examples/annotations.tab -v -o examples/transporter_coverage.tab --orftable examples/orf2trans.tab