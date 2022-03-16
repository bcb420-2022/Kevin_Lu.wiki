## Objective

Estimated duration: 10+ hours

## Progress

I fixed the `saveRDS` error in A1; the version in my markdown was missing the object to save, and I must have missed this probably by running in console in the first time around and then knitting the document missed that code as it was in the "first run" branch for the initial dataset download. This is relevant as the same data loading code is needed for this assignment.

I start out with the report structure so I don't miss any details at the end. I also add a GitHub Actions workflow to automatically run the knit command from Quercus just to be very confident that it will work for somebody else this time.

Due to the formatting issues from A1, I combined the important preprocessing code from A1 in one block that has all output suppressed. This is still only run once to speed up knitting and saved to disk.

Tried to do an initial heatmap after `t(scale(t(` to do row normalization, but it resulted in
```
Set `ht_opt$message = FALSE` to turn off this message.
Error in hclust(get_dist(submat, distance), method = method) : 
  NA/NaN/Inf in foreign function call (arg 10)
```
even though 
```
> any(is.na(t(scale(t(normalized_counts)))))
[1] FALSE
> any(is.infinite(t(scale(t(normalized_counts)))))
[1] FALSE
```

Differential expression analysis is done, though it is odd that none pass correction.

Added an introduction to the dataset in question with the authors' own experimental design figure.

Plots are done and I'm relieved to see that the groups are indeed clustering, which is a good sign. Not super confident on the MA plot of genes of interest.

I think due to spending too much time messing around plots at the start and end, I've run a bit short on time for overrepresentation analysis and interpretation. Let's go with g:Profiler for familiarity and speed and run the query in the browser as I am limited on time to do it in R.

I print out the lists with R and paste the lists into the browser, describing my methodology for reproducibility. Thankfully, the results are expected. Most exciting are the "response to virus" hits from the upregulated list, and lower down on the list of results from WikiPathways, I actually got a hit related to SARS-CoV-2! This isn't the top hit though, so it's not going in the report per methodology, though it might if the query was done in R.

This matches the authors, who say it's a typical antiviral and profibrotic response, which makes for easy interpretation, though I'm short on time to go hunting for other literature on these pathways.

## Results

See the document: https://github.com/bcb420-2022/Kevin_Lu/blob/main/A2_Kevin_Lu.Rmd

It seems like the GitHub Actions workflow was inconsistent on whether it could download the figure from PubMed. This is _probably_ a problem with PubMed; maybe too many bad actors use GitHub Actions and thus got the IP range rate-limited?

## Conclusion and outlook

A little tired, but somewhat rewarding! I should fix my schedule a bit so I'm more satisfied with the final product. I should also look into how to add additional references that aren't BibTeX when I'm using BibTeX, since all I could do for this assignment was add the preformatted citations before the generated ones.



