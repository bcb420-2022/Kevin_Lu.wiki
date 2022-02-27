## Objective

(copied from assignment requirements  on Quercus)

Find an annotation data set (excluding GO and Reactome which I have outlined below as an example) for human genes - any data set that adds functional, process, location, disease status ... to a set of genes.

Find out the following information:
- What sort of data is it? What sort of information does it offer us?
- When and where was it published? Was it published?
- Is this annotation set updated regularly or is it a static source?
- Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
- How is the data formatted and released? Does it exist in some sort of standard file format?
- What identifiers are associated with these annotations?

Estimated duration: 2 hours total

## Progress

Selected the [UCSC Genome Browser Project](https://genome.ucsc.edu/). Now answering questions. Also working through [GForm](https://docs.google.com/forms/d/e/1FAIpQLSe9qUgDCKK1eVf84YB106l2orWTgUMEImpsZEqjU_5Ie8kRnQ/viewform)

## Results

### What sort of data is it? What sort of information does it offer us?

The [UCSC Genome Browser Project](https://genome.ucsc.edu/) hosts a wide variety of primarily genomic data. We can obtain the DNA sequence, chromosome number, and position for a gene from a number of genome assembles for model species, including humans. We can also pull [variant annotations](https://genome.ucsc.edu/cgi-bin/hgVai) to predict functional effects of those mutations.

### When and where was it published? Was it published?

According to the [project's own history](https://genome.ucsc.edu/goldenPath/history.html), it was first informally published on the web in 2000 as part of the International Human Genome Project. That paper was formally published the year after. The project has continued to publish papers, including most recently this year, ["Variant interpretation: UCSC Genome Browser Recommended Track Sets"](https://onlinelibrary.wiley.com/doi/10.1002/humu.24335).

### Is this annotation set updated regularly or is it a static source?

According to the FAQ, downloads are updated nightly. Mirrors may update at a slower, weekly pace.

### Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

Link on the web: https://genome.ucsc.edu/

### How is the data formatted and released? Does it exist in some sort of standard file format?

A wide variety of access methods including through the Genome Browser, direct download, FTP, REST APIs, MySQL access, etc. are available. For sequencing data, we can download gzipped FASTA and 2bit files. We can also provide variant calls through VCFs and get tab-delimited or HTML predictions that are comparable to Ensembl's tools.

### What identifiers are associated with these annotations?

- Gene symbols
- Ensembl IDs
- RefSeq IDs

## Conclusion and outlook

Successful 🎉 