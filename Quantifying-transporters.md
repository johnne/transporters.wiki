To use your transporters definitions for quantification you will need the following:  
* A transporter definitions file ([example](https://github.com/johnne/transporters/blob/master/results/transport-clusters.tab))
* Abundance values for genes in your dataset ([example](https://github.com/johnne/transporters/blob/master/examples/coverage.tab))  
* Protein family annotations for the genes in your dataset ([example](https://github.com/johnne/transporters/blob/master/examples/annotations.tab))

Run the script to calculate transporter abundance in your data

    python scripts/quantify.py -d results/transport-clusters.tab -a examples/annotations.tab -q examples/coverage.tab -o examples/transporters.cov.tab