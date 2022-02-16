## Objective

Estimated duration: 10+ hours total

## Progress

Scanned for datasets from GEO. I had a shortlist of a bunch of datasets from my lab in the past, but I don't think they are very applicable to this course as they contain methylation data rather than transcriptomic, and most are cancerous. scRNAseq is also very popular, but those aren't valid selections either. I'm looking for human transcriptome series related to SARS-CoV-2, but they may be scRNAseq or too recent to have a publication.

I had selected [GSE181005](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE181005), however, if this proves inappropriate due to lack of publication for its recency, I could go with [GSE185657](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE185657) instead.

Though the latter does not have a raw counts matrix file, it can easily be constructed from the supplementary tarball, which placed the counts into one file per sample for some reason.

Once the matrix was constructed, proceeding with normalization was largely straightforward. However, I ran very close to time at the end. I should manage my time and various commitments better, as the final effort here lacks polish.

## Results

https://github.com/bcb420-2022/Kevin_Lu/blob/main/A1.Rmd

## Conclusion and outlook

I will assign more focused time to assignments in this course ahead of the deadline. If permitted, I would amend the notebook to define functions so the plotting code could be reused for before and after normalization.
