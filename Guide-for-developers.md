# Developing R packages

## Rationale

1. R packages is a convenient way of encapsulating your programs and transfer them across platforms, such as between a computational cluster (ex. our CREATE) and your own personal computer.
2. R packages reduces the overhead work of maintaining dependencies in a stack of loosely associated R and Rmd scripts by centralising the dependency settings for the whole package.
3. Functions in an R package can be annotated with documentation compatible with R studio.
4. R packages have a versioning system which can be synced to Git-branches/versions to obtain 'freeze' versions and an otherwise organised version system to represent additions and/or bug-fixes.

## Setting up a project in R studio

Create your repository on GitHub with pre-generated files corresponding to the license etc that you want to use. Clone and check out this repository folder to your hard drive.

In R studio, navigate to 'File/New project...' and choose 'R Package', and create the project in the checked out repository folder to merge the R project files with the GitHub specific files. This will set up the project with the right settings to build an R package from your project structure. Do not forget to add all new files from the R project structure to the Git repository.

## R package and GitHub project structure

The folder structure of your project should now look something like this:

Root folder [Project folder in the name of the package (project_name) and repository (but not always)]  
.  
. . . project_name.Rproj [The project file - contains metadata about this project being an R package project]  
.  
. . . DESCRIPTION [R package specific file with package text metadata, such as name, title, version, license, contact info, short description etc]  
.  
. . . NAMESPACE [R package specific file defining which dependencies should be loaded for all of the package functions]  
.  
. . . LICENSE [GitHub specific file containing the full license text]  
.  
. . . README.md [GitHub specific readme file which will be rendered on the repository front page]  
.  
. . . R [R package specific folder which should contain the R code you want to include in the built package (functions and objects)]  
.&emsp;&emsp;&emsp;.  
.&emsp;&emsp;&emsp;. . . function1.R  
.&emsp;&emsp;&emsp;.  
.&emsp;&emsp;&emsp;. . . function2.R  
.  
. . . man  [R package specific folder containing manual entries; files with documentation corresponding to files in the R folder]  
.&emsp;&emsp;&emsp;.  
.&emsp;&emsp;&emsp;. . . function1.Rd  
.&emsp;&emsp;&emsp;.  
.&emsp;&emsp;&emsp;. . . function2.Rd

## Developing your package, general

R studio will have filled in all pre-made files with template data. In addition, there is an example R code file 'R/hello.R' with a corresponding documentation file 'man/hello.Rd' which are used to demonstrate the documentation feature.

## Developing your package - DESCRIPTION
<img width="611" alt="image" src="https://user-images.githubusercontent.com/16742853/235706760-ce2d0568-1ea1-4b38-a289-f743df33766f.png">

This is the template DESCRIPTION file with the package name filled i; 'tngpipeline'. The package name in this file defines the name of the package irrespective of the project folder name or the repository name. We should try to harmonise these though.
The version will control under which version the package will be installed and treated by R.

## Developing your package - NAMESPACE
<img width="471" alt="image" src="https://user-images.githubusercontent.com/16742853/235709633-10c8e35c-2b18-4b47-a021-188b86b52fdd.png">

Add dependencies to this file following the required format. Note: this file uses the syntax ``import(mypackage)`` rather than ``library(mypackage)`` or ``require(mypackage)``.

## Developing your package - README.md

This file is version controlled by the repository and it may be an idea to put online only documentation parts that change more frequently in the Wiki-section of the GitHub repository, which is not covered by the repository versioning.

## Developing your package - documenting your functions

<img width="471" alt="image" src="https://user-images.githubusercontent.com/16742853/235715171-ac827c01-e42a-4e27-98a3-5700e95def57.png">

Use the template for the ``hello()`` function in 'R/hello.R' and 'man/hello.Rd' to document your function. You will need to have one documentation file per R file. While it is technically possible to have multiple functions and objects defined in each R file, I don't know ho w documentation will be linked to these from the corresponding documentation file in that case.

## Other code and files

If you have other folders that are not part of the R package standard folders, these will not impact your R package nature of the project. For example, you can have other scripts in other folders than R, such as our 'scripts' folder, that will not be built into the package, but are still version controlled as part of the repository.


## Building the R package

To build the R package in R studio you select 'Build/Clean and rebuild' which will check the validity of the code and install the package locally in your default location for packages. The package will also be loaded in the current project. If there are any code or configuration errors, these may cause the package to not build.

## Distributing the R package through GitHub

Make sure you add, commit, and push all the project files to GitHub.
```
#Example
#Run in the project folder
git pull #may not be needed, but just to be sure you have the latest repository version
git status #see which files are added, updated, need to be added etc
git add project_name.Rproj
git add DESCRIPTION
git add NAMESPACE
git add R
git add man
git commit -a -m "Added R package structure"
git push
```

The package can then be installed anywhere with access to GitHub. You will need to install the 'devtools' package for this (available on CRAN, i.e. you can install with 'install.packages('devtools')')
```
devtools::install_github("johanzvrskovec/shru") #will install the remote main branch from an unprotected public repository
```

Our repository is private however, so you need to verify yourself - YOUR_PAT is where you need to add your personal access token (PAT). See [these instructions](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) on how to create a GitHub PAT. You do not need to authenticate for public repositories.
```
devtools::install_github("tnggroup/genetic_correlations", auth_token = "YOUR_PAT")
```

You can install the package using a specific branch or tag, which could be set to correspond to a fixed version freeze or different package flavours.
```
devtools::install_github("tnggroup/genetic_correlations",ref = 'edits_after_test_jz', auth_token = "YOUR_PAT")
```

You can then access all content defined in the R folder of your built package though ``mypackage::myfunction()`` or ``mypackage::myobject`` or  without the mypackage:: notation by using ``library(mypackage)`` or ``require(mypackage)``.


# Working with Google Sheets in R

We're using the dependencies 'googledrive' and 'googlesheets4' to communicate with Google Sheets.

On computers with graphical user interfaces, such as your laptop, these packages handle logins to a protected Google Sheet using your credentials entered through your web-browser and then cached in a default place. On CREATE we can't use this method, but need to send the credentials using a service account token (SAT). I have created a SAT for the new copy of the GWAS repository metadata spreadsheet using my account which we can use as service account. In the code, the file containing the SAT must be specified as part of the authentication. The code here is based on [this guide](https://gargle.r-lib.org/articles/non-interactive-auth.html).
```
#example
serviceAccountTokenPath=normalizePath("/scratch/prj/gwas_sumstats/tngpipeline/tngpipeline-8130dbd7d58a.json",mustWork = T)
drive_auth(email = "johan.kallberg_zvrskovec@kcl.ac.uk", path = serviceAccountTokenPath)
gs4_auth(token = drive_token())

```