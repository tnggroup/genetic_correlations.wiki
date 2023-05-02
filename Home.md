# Overview

[Repository metadata](https://docs.google.com/spreadsheets/d/1gjKI0OmYUxK66-HoXY9gG4d_OjiPJ58t7cl-OsLK8vU/edit#gid=0) (please use this new Google spreadsheet copy accessible from this link rather than any older copies, as it has been updated with the contents from the web-app database). The sheet serves as a database for the metadata and can be edited manually in addition to being updated when importing new datasets into the repository. Contact Johan Källberg Zvrskovec for access.
 
The TNG group GWAS summary statistics collection is managed by Gerome Breen's TNG group and contains GWAS summary statistics data collected from both public and private sources. As some of the datasets have use restrictions, access to the GWAS summary statistics collection can be obtained through a collaboration with the TNG group where the user is required to follow the corresponding guidelines for each dataset and for the platforms where the data is stored.
 
The GWAS summary statistics collection consists of GWAS summary statistics file data in various stages of cleaning and harmonisation. On top of the file data, the collection contains metadata about each dataset, which is stored in the metadata Google-sheet.
 
The collection has previously used a web-application, only accessible from within the SGDP centre, to administrate the upload and processing of GWAS summary statistics. Currently, the TNG group is refurbishing the summary statistics pipeline to make it simpler, easier to maintain, and to update the harmonisation and processing steps.
 
File data is located on the CREATE HPC under the folder
/scratch/prj/gwas_sumstats
(previously on Rosalind under /scratch/groups/gwas_sumstats, or even older /mnt/lustre/groups/ukbiobank/sumstats)
 
# How to contribute to the repository
You may put new original sumstat files under /scratch/groups/gwas_sumstats/new for future standard processing and database entry. You may use the provided documentation standard in ANNOTATE_YOUR_NEW_GWAS_SUMSTAT_TEMPLATE.txt (located in the folder) to make it possible to import the data later in an automated fashion.
 
If you have edit permission in the metadata spreadsheet, you may also manually edit the metadata there.
 
We are rebuilding the way we process the summary statistics collection and the web-app should not be used for uploading new sumstats. (deprecated) This [guide](https://docs.google.com/document/d/1X68rwW3WPeuMr555iQMNc68LYlbTk5AT30KmJpi1U_A/edit?usp=sharing) explained the old procedure.
# Resources
The previous web-tool database, containing documentation of all datasets in the repository, has been saved under the [Genetic Correlations pipeline collaborative project](https://github.com/tnggroup/genetic_correlations). You can read the database content by accessing the [tsv-export](https://raw.githubusercontent.com/tnggroup/genetic_correlations/main/data_gwas_sumstats_repository_2021/database_export_gwas_reference_category_phenotype.tsv?token=GHSAT0AAAAAABT5JLLVT3LSEFRFK2UCHQQUYXQ2OVA) or the [R-dataset export](https://github.com/tnggroup/genetic_correlations/blob/main/data_gwas_sumstats_repository_2021/database_export_gwas_reference_category_phenotype.Rds?raw=true).
[Psychiatric Genomics Consortium (PGC)](https://www.med.unc.edu/pgc/) (has original PGC datasets)
 
[GWAS Catalog](https://www.ebi.ac.uk/gwas/) (an online database of published GWAS studies)
 
(inactivated) The Cool Web-tool to upload GWAS summary statistics to our GWAS database: http://10.200.105.5/ (you need to have a VPN connection towards Rosalind activated, with Tunnelblick for example)
# Contact

 
If you experience any problems with any of the repository resources, or have other queries, please contact Johan Källberg Zvrskovec.
