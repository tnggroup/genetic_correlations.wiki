# Overview

[Repository metadata](https://docs.google.com/spreadsheets/d/1gjKI0OmYUxK66-HoXY9gG4d_OjiPJ58t7cl-OsLK8vU/edit#gid=0) (please use this new Google spreadsheet copy accessible from this link rather than any older copies, as it has been updated with the contents from the web-app database). The sheet serves as a database for the metadata and can be edited manually in addition to being updated when importing new datasets into the repository. Contact Johan Källberg Zvrskovec for access.
 
The TNG group GWAS summary statistics collection is managed by Gerome Breen's TNG group and contains GWAS summary statistics data collected from both public and private sources. As some of the datasets have use restrictions, access to the GWAS summary statistics collection can be obtained through a collaboration with the TNG group where the user is required to follow the corresponding guidelines for each dataset and for the platforms where the data is stored.
 
The GWAS summary statistics collection consists of GWAS summary statistics file data in various stages of cleaning and harmonisation. On top of the file data, the collection contains metadata about each dataset, which is stored in the metadata Google-sheet.
 
The collection has previously used a web-application, only accessible from within the SGDP centre, to administrate the upload and processing of GWAS summary statistics. Currently, the TNG group is refurbishing the summary statistics pipeline to make it simpler, easier to maintain, and to update the harmonisation and processing steps.
 
File data is located on the CREATE HPC under the folder
/scratch/prj/gwas_sumstats
(previously on Rosalind under /scratch/groups/gwas_sumstats, or even older /mnt/lustre/groups/ukbiobank/sumstats)

For an overview of the file structure and metadata, please see the [resources page](https://github.com/tnggroup/genetic_correlations/wiki/1.-Resources).
 
# How to contribute to the repository
See the [How-to-contribute-to-the-repository](https://github.com/tnggroup/genetic_correlations/wiki/2.-How-to-use-and-contribute-to-the-repository) section about how to submit data. Please do not add metadata to the spreadsheet unless the files are also immediately processed and moved to the repository storage folders (original, cleaned, munged etc), as other users may rely on the spreadsheet to describe what files are available.
 
We are rebuilding the way we process the summary statistics collection and the web-app should not be used for uploading new sumstats. (deprecated) This [guide](https://docs.google.com/document/d/1X68rwW3WPeuMr555iQMNc68LYlbTk5AT30KmJpi1U_A/edit?usp=sharing) explained the old procedure.

# Contact

If you experience any problems with any of the repository resources, or have other queries, please contact Johan Källberg Zvrskovec.
