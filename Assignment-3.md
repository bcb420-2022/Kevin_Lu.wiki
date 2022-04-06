## Objective

Estimated duration: 10+ hours

## Progress

Apparently the GSEA-enabled image isn't as equipped as the regular image to produce R Markdown so I had to switch back to `risserlin/bcb420-base-image:winter2022`

Frustratingly, `risserlin/em_base_image:version_with_bioc_3_13` seems to have an incredibly unstable RStudio. Regardless of whether the host side was on port 8787 or not and whether authentication was enabled or not, it ended up in a rapid redirect-reload loop. I will have to use this from the command-line then. Probably too much time was spent troubleshooting this.

Downloaded https://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt (April 1 release) based on the assignment.

Several bad attempts at GSEA:
- `./gsea-cli.sh GSEA` is the wrong command, should be `GSEAPreRanked`
- Ensembl IDs do not work as they don't match the gmt with HGNC IDs; result set will be empty
- must drop rows for missing HGNC IDs as they can't be matched. GSEA will actually interpret such a line as having only 1 column
- using a not-meaningful value for rank; should be `-log10(PvValue) * sign(logFC)`

The RNG setting did not affect the above, but I did try a different value just in-case it was the problem.

I failed to change Cytoscape working directory in Windows. This was also probably too much time spent troubleshooting as Cytoscape takes longer to start than Visual Studio even. Instead I moved needed files to a directory on the Windows side and used absolute paths in the command line. Found needed numbers by analyzing enrichment map as undirected graph.

Cytoscape manual spreading and labelling clusters for theming went really well. [Note from the future: this was wrong]

Dark matter analysis proves troublesome. It took some time to figure out exactly what the purpose of the code was. But I've figured out the heatmaps since they're analogous to the heatmaps from last time.

Now that the code and diagramming is done, all that remains is to write and format and pull the desktop Cytoscape stuff over into the notebook.

Done write-up for GSEA section.

I need to recreate some Cytoscape plots as I misinterpreted the sequence of steps. It should be:
- initial
- annotated with clusters
- publication ready by spreading
- collapse to just the clusters

Done interpretation write-up. Thankfully finding additional literature this time was easy because the results were expected. We already know the spike protein induces an immune response prior to COVID-19 thanks to SARS, and everybody knows now that the mRNA vaccines target it.

The next morning I reached out to the professor for guidance on the Cytospace plots. I was able to confirm the above sequence of steps and fix the enrichment maps. Before, I wasn't sure how to collapse to just the clusters, but her response was helpful.

Unfortunately, manually readjusting the nodes to not have their labels overlap takes quite some time. Maybe there is some way to automatically do it that I missed for future use... This also means the original manual adjusting I did was a waste of time, since the map had yet to be annotated with clusters.

With the plots fixed though, that's the final submission, for real, before further late penalties apply.

## Results

https://github.com/bcb420-2022/Kevin_Lu/blob/main/A3_Kevin_Lu.Rmd

Submitted late

## Conclusion and outlook

GitHub Pages would be nice for future years with all the HTMLs in repositories. Hopefully I do better on this assignment than before and no requirements are missing...

