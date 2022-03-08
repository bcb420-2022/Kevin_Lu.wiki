## Objective

(copied from assignment requirements on Quercus)

Use this list of genes [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:

- Data sources : Reactome, Go biologoical process, and Wiki pathways
- Multiple hypothesis testing - Benjamini hochberg

Answer the questions below:

1. What is the top term returned in each data source?
1. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
1. How many genes from our query are found in the above genesets?
1. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
1. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
1. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?


Estimated duration: 2 hours total

## Progress

Got most done before class by following the steps. Amended the last two a bit based on class discussion.

## Results

### What is the top term returned in each data source?

**Reactome:** Immune System (REAC:R-HSA-168256), <i>p<sub>adj</sub> = 6.800 &times; 10<sup>-78</sup></i>

**GO biological process:** immune system process (GO:0002376), followed by immune system (GO:0006955), tied <i>p<sub>adj</sub> = 7.171 &times; 10<sup>-150</sup></i>

**WikiPathways:** TYROBP causal network in microglia (WP:WP3945), followed by Allograft Rejection (WP:WP2328), tied <i>p<sub>adj</sub> = 1.161 &times; 10<sup>-20</sup></i>

### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

term | T
--- | ---
immune system process (GO:0002376) | 2748
Immune System (REAC:R-HSA-168256) | 2041
TYROBP causal network in microglia (WP:WP3945) | 63

### How many genes from our query are found in the above genesets?

term | T &cap; Q
--- | ---
immune system process (GO:0002376) | 287
Immune System (REAC:R-HSA-168256) | 218
TYROBP causal network in microglia (WP:WP3945) | 27

### Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes for Reactome and GO biological pathways only.

term | p<sub>adj</sub> | T | T &cap; Q
--- | --- | --- | ---
antigen processing and presentation (GO:0019882) | 3.764 &times; 10<sup>-39</sup> | 127 | 43
Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell (REAC:R-HSA-198933) | 1.150 &times; 10<sup>-27</sup> | 181 | 46 

### Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Related to lymphocytes, particularly T cells, if looking at the top few for all three sources

i.e. immune system

### Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

Surprisingly none in the top. When the full results are pulled, they are heat-related pathways

## Conclusion and outlook

Success :tada:

Feel more prepared for the assignment.