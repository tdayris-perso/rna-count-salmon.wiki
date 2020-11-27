# Pipeline content

## Global workflow

This workflows takes fastq files, genome sequences and annotations as input, and returns abundance estimates along side with optional quality metrics.

If you use this pipeline, cite them all, please!

### FastQC

[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) stands for FastQ Quality Control. There is no publication associated with this tool, however, it remains an inescapable classic in bioinformatics.

This tool compiles a lot of informations about the raw reads obtained from sequencers. Actually, this tool does not perform any process **required** for the whole counting analysis; however, it's a good practice.

Citation:

*   Andrews, Simon. "FastQC: a quality control tool for high throughput sequence data." (2010).

### MultiQC

[MultiQC](https://multiqc.info/), just like FastQC, do not have any other purpose than quality metrics. It gathers all Flagstat and all FastQC individual metrics into one single report.

Citation:

*   Ewels, Philip, et al. "MultiQC: summarize analysis results for multiple tools and samples in a single report." Bioinformatics 32.19 (2016): 3047-3048.


### Salmon

[Salmon](https://salmon.readthedocs.io/) is a tool for transcript quantification from RNA-seq data. It uses pseudo-mapping to compute quantification estimates on transcripts.

Citation:

*   Patro, Rob, et al. “Salmon provides fast and bias-aware quantification of transcript expression.” Nature Methods (2017).

### Snakemake

[Snakemake](https://snakemake.readthedocs.io) is a pipeline/workflow manager written in python. It is used to handle the tools interaction, dependencies, command lines and cluster reservation. It is the skeleton of this pipeline. This pipeline is powered by the [Snakemake-Wrappers](https://snakemake-wrappers.readthedocs.io), the [Snakemake Workflows](https://github.com/snakemake-workflows), and the [conda](https://anaconda.org) project.

Citation:

*   Köster, Johannes, and Sven Rahmann. "Snakemake—a scalable bioinformatics workflow engine." Bioinformatics 28.19 (2012): 2520-2522.

## Understanding methodology

If you want to understand the whole ideas behind this pipeline, please read the following (tools above are not repeated):

1.  Roberts, Adam, et al. [Improving RNA-Seq expression estimates by correcting for fragment bias.](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2011-12-3-r22) Genome Biology 12.3 (2011): 1.
1.  Love, Michael I., Hogenesch, John B., Irizarry, Rafael A. [Modeling of RNA-seq fragment sequence bias reduces systematic errors in transcript abundance estimation.](https://www.nature.com/articles/nbt.3682) Nature Biotechnology 34.12 (2016).
1.  Soneson C, Love MI and Robinson MD. [Differential analyses for RNA-seq: transcript-level estimates improve gene-level inferences](file:///home/tdayris/Documents/Projects/B17_FROL/Treatment_modif/report.html) F1000Research 2016, 4:1521
1.  Srivastava A, Sarkar H, Gupta N, Patro R; [RapMap: a rapid, sensitive and accurate tool for mapping RNA-seq reads to transcriptomes](https://academic.oup.com/bioinformatics/article/32/12/i192/2288985), Bioinformatics, Volume 32, Issue 12, 15 June 2016, Pages i192–i200
1.  Bray N.L. et al. . ( 2016) [Near-optimal probabilistic RNA-seq quantification.](https://www.nature.com/articles/nbt.3519) Nature Biotech., 34(5), 525-527.
1.  Ceppellini, r., Siniscalco, M. & Smith, C.A. [The estimation of gene frequencies in a random-mating population](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1469-1809.1955.tb01360.x) Ann. Hum. Genet. 20, 97–115 (1955)
1.  Dempster, A.P., Laird, N.M. & rubin, D.B. J. R. [Maximum Likelihood from Incomplete Data via the EM Algorithm](https://www.jstor.org/stable/2984875) Stat. Soc. Ser. B 39, 1–38 (1977)
1.  Chambers, John M., and Trevor J. Hastie, eds. [Statistical models in S.](https://sksznwbat01.storage.googleapis.com/MDQxMjA1MzAxMg==01.pdf) Vol. 251. Pacific Grove, CA: Wadsworth & Brooks/Cole Advanced Books & Software, 1992.
1.  Harold J. Pimentel, Nicolas Bray, Suzette Puente, Páll Melsted and Lior Pachter, [Differential analysis of RNA-Seq incorporating quantification uncertainty](https://www.nature.com/articles/nmeth.4324), Nature Methods (2017)
1.  Kanitz, A., Gypas, F., Gruber, A. J., Gruber, A. R., Martin, G., & Zavolan, M. (2015). [Comparative assessment of methods for the computational inference of transcript isoform abundance from RNA-seq data.](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0702-5) Genome biology, 16(1), 150.
1.  Dillies, M. A., Rau, A., Aubert, J., Hennequet-Antier, C., Jeanmougin, M., Servant, N., … & Guernec, G. (2013). [A comprehensive evaluation of normalization methods for Illumina high-throughput RNA sequencing data analysis.](https://academic.oup.com/bib/article/14/6/671/189645) Briefings in bioinformatics, 14(6), 671-683.
1.  Storey, J. D., & Tibshirani, R. (2003). [Statistical significance for genomewide studies.](http://www.pnas.org/content/100/16/9440.short) Proceedings of the National Academy of Sciences, 100(16), 9440-9445.
