We recommend to use OmicsEV with docker. If a user really wants to use OmicsEV without docker, the following code can be used to install OmicsEV in a local computer. Since there are many dependent packages needed to be installed, it may get errors when install some of the pakcages. Users may need to fix the errors case by case. If users need help, please open an issue at https://github.com/bzhanglab/OmicsEV/issues and provide R code to reproduce the errors and a screenshot of the error message.

First install R 4.0.3 and then install OmicsEV using the following code:

```R
# Install the development version of OmicsEV from GitHub:
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
install.packages("remotes")
BiocManager::install("theislab/kBET",update=FALSE,ask=FALSE)
require(devtools)
install_version("randomForest", version = "4.6-14", repos = "http://cran.r-project.org/",upgrade=FALSE)
install_version("missForest", version = "1.4", repos = "http://cran.r-project.org/",upgrade=FALSE)
install_version("rjson", version = "0.2.20", repos = "http://cran.r-project.org/",upgrade=FALSE)
install_version("GetoptLong", version = "1.0.4", repos = "http://cran.r-project.org/",upgrade=FALSE)
install_version("DiscriMiner", version = "0.1-29", repos = "http://cran.r-project.org/",upgrade=FALSE)
install_version("MALDIquant", version = "1.19.3", repos = "http://cran.r-project.org/",upgrade=FALSE)
install_version("locfit", version = "1.5-9.4", repos = "http://cran.r-project.org/",upgrade=FALSE)

BiocManager::install("wenbostar/metaX",update=FALSE,ask=FALSE)
BiocManager::install("bzhanglab/NetSAM",update=FALSE,ask=FALSE)
#BiocManager::install("AnalytixWare/ShinySky")
BiocManager::install("doMC",update=FALSE,ask=FALSE)
BiocManager::install("bzhanglab/OmicsEV",update=FALSE,ask=FALSE)
install_version("knitr", version = "1.31", repos = "http://cran.r-project.org/",upgrade=FALSE)
```
