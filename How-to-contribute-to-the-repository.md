# I have a file but am not ready to submit it to the repository yet
You may put new original sumstat files under /scratch/groups/gwas_sumstats/new for future standard processing and database entry. You may use the provided documentation standard in ANNOTATE_YOUR_NEW_GWAS_SUMSTAT_TEMPLATE.txt (located in the folder) to make it possible to import the data later in an automated or manual fashion. Please do not add metadata to the spreadsheet unless the files are also processed and moved to the repository storage folders (original, cleaned, munged etc).

# I want to submit my file and metadata to the repository
If you have edit permission in the metadata spreadsheet, you may also manually add and edit the metadata there. Please select an unused code for your new GWAS sumstat according to the sort code you want to use. Note that the spreadsheet may not be fully sorted in alphabetic order. Then either clean and munge the file manually using your own tools and transfer files to their corresponding folder, or use the pipeline software to run the standardised pipeline cleaning and munging procedures.

# I added my metadata to the spreadsheet and want to be able to use the GWAS summary statistics pipeline
On CREATE or elsewhere you will need to install the pipeline R package. If you are on CREATE, you will need to provide your GitHub personal access token (PAT) as the pipeline repository is protected. Enter your own PAT in place of 'YOUR_PAT'. You may have to install the devtools package to be able to install R packages from GitHub with it. You can then run the standard pipeline clean and munge routine from within R.
```{r}
devtools::install_github("tnggroup/genetic_correlations",ref = 'main', auth_token = "YOUR_PAT")

tngpipeline::standardPipelineCleanAndMunge(
filePaths = filePaths,
traitCodes = traitCodes,
traitNames = traitNames,
referenceFilePath = referenceFilePath,
n_threads = n_threads,
keep_indel = keep_indel,
maf_filter = maf_filter,
info_filter = info_filter,
pathDirOutput = pathDirOutput
)

```

There is also a command line program to launch the package routines as part of the pipeline R package GitHub project. You need to clone the repository to get access to this R file. If you are on CREATE you will also need to authenticate yourself because of our protected repository.
```{shell}
git clone https://github.com/tnggroup/genetic_correlations.git
```

# I added my metadata to the spreadsheet and want to clean my file with the GWAS summary statistics pipeline command line program

This is an example of using the command line program and cleaning the BODY14 GWAS sumstats which we have added information about to the spreadsheet and moved the file for to the 'original' folder. We specify the file to munge, that we want to put it in the 'cleaned' folder, and that we want to use the light cleaning filters. Change the path to the program R file to wherever you have cloned the repository.
```{shell}
sbatch --time 01:00:00 --partition cpu --job-name="clean" --ntasks 1 --cpus-per-task 5 --mem 64G --wrap "Rscript ~/project/genetic_correlations/scripts/cleaning/runStandardCleanAndMunge.R -f '/scratch/prj/gwas_sumstats/original/bmi.giant-ukbb.meta-analysis.combined.23May2018.txt.gz' -c 'BODY14' -o '/scratch/prj/gwas_sumstats/cleaned' --filter.maf 0.001 --filter.info 0.6" --output "BODY14.$(date +%Y%m%d).out.txt"
```


