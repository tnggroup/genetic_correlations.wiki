# Developing R packages


## Rationale

1. R packages is a convenient way of encapsulating your programs and transfer them across platforms, such as between a computational cluster (ex. our CREATE) and your own personal computer.
2. R packages reduces the overhead work of maintaining dependencies in a stack of loosely associated R and Rmd scripts by centralising the dependency settings for the whole package.
3. Functions in an R package can be annotated with documentation compatible with R studio.
4. R packages have a versioning system which can be synced to Git-branches/versions to obtain 'freeze' versions and an otherwise organised version system to represent additions and/or bug-fixes.

## Setting up a project in R studio

Create your repository on GitHub with pre-generated files corresponding to the license etc that you want to use. Clone and check out this repository folder to your hard drive.

In R studio, navigate to File/New project... and choose 'R Package', and create the project in the checked out repository folder to merge the R project files with the GitHub specific files. This will set up the project with the right settings to build an R package from your project structure. Do not forget to add all new files from the R project structure to the Git repository.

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

