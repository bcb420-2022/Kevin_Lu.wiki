## Objective

(copied from assignment requirements on Quercus)

**Practise using GSEA**

Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters:

- [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
- genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from March 1, 2021 containing GO biological process, no IEA and pathways.
- maximum geneset size of 200
- minimum geneset size of 15
- gene set permutation

and answer the following questions in your journal:

1. Explain the reasons for using each of the above parameters.
1. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
   1. What is its pvalue, ES, NES and FDR associated with it.
   1. How many genes in its leading edge?
   1. What is the top gene associated with this geneset.

## Progress

This is also noted in [Assignment 3]](/bcb420-2022/Kevin_Lu/wiki/Assignment-3), but I had stability issues with the Docker image containing GSEA 4.1, so I used a shell instead.
After downloading `Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt` from the Bader lab (also used for the assignment), I created a shell inside the container, switched to the GSEA directory, and ran the following command.

```bash
./gsea-cli.sh GSEAPreRanked -gmx ../projects/Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt -rnk ../projects/MesenvsImmuno_RNASeq_ranks.rnk -collapse false -nperm 1000 -scoring_scheme weighted -rpt_label Homework  -plot_top_x 20 -rnd_seed 12345  -set_max 200 -set_min 15 -zip_report false -out ../projects/ > ../projects/gsea_output.txt
```

This runs pretty quickly. Looking at the results in the browser...

- 3014 / 5313 gene sets are upregulated in phenotype na_pos
- 1465 gene sets are significant at FDR < 25%
- 801 gene sets are significantly enriched at nominal pvalue < 1%
- 1153 gene sets are significantly enriched at nominal pvalue < 5%

- 2299 / 5313 gene sets are upregulated in phenotype na_neg
- 1282 gene sets are significantly enriched at FDR < 25%
- 705 gene sets are significantly enriched at nominal pvalue < 1%
- 1006 gene sets are significantly enriched at nominal pvalue < 5%

- The dataset has 15194 features (genes)
- Gene set size filters (min=15, max=200) resulted in filtering out 13223 / 18536 gene sets
- The remaining 5313 gene sets were used in the analysis

## Results

1. We set upper and lower limits on the gene set size so our results are not distorted by not-well annotated genes and also genes that are annotated for just about everything and aren't necessarily unique to our experiment. We try with permutations to improve the significance estimates of GSEA by having more samples to compare phenotypes.
1. Mesenchymal: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
   - FDR pvalue: 0.000
   - FDR qval: 0.000
   - ES: 0.86
   - NES: 2.54
   - genes in leading edge: 145
   - top gene: [FBN1](https://ensembl.org/Search/Results?q=FBN1)
  Immunoreactive: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE
   - FDR pvalue: 0.000
   - FDR qval: 0.000
   - ES: -0.86
   - NES: -2.91
   - genes in leading edge: 80
   - top gene: [PROCR](https://ensembl.org/Search/Results?q=PROCR)

## Conclusion and outlook

I should have done this earlier instead of at the same time as Assignment 3. It would have really paved the way for the first portion of the assignment.