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

    Explain the reasons for using each of the above parameters.
    What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
        What is its pvalue, ES, NES and FDR associated with it.
        How many genes in its leading edge?
        What is the top gene associated with this geneset.

## Progress

This is also noted in Assignment 3, but I had stability issues with the Docker image containing GSEA 4.1, so I used a shell instead.
After downloading `Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt` from the Bader lab (also used for the assignment), I created a shell inside the container, switched to the GSEA directory, and ran the following command.

```bash
./gsea-cli.sh GSEAPreRanked -gmx ../projects/Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt -rnk ../projects/MesenvsImmuno_RNASeq_ranks.rnk -collapse false -nperm 1000 -scoring_scheme weighted -rpt_label Homework  -plot_top_x 20 -rnd_seed 12345  -set_max 200 -set_min 15 -zip_report false -out ../projects/ > ../projects/gsea_output.txt
```

## Results

## Conclusion and outlook