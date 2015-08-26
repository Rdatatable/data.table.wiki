**v1.9.4 on CRAN 2 Oct 2014** ` `[Check status](http://cran.r-project.org/web/packages/data.table/index.html)
```R
install.packages("data.table")        # install it
library(data.table)                   # load it
example(data.table)                   # run some examples
?data.table                           # read
?fread                                # read
update.packages()                     # keep up to date
```
**v1.9.5 in development from GitHub** [![Build Status](https://travis-ci.org/Rdatatable/data.table.svg?branch=master)](https://travis-ci.org/Rdatatable/data.table) [Latest news](https://github.com/Rdatatable/data.table)<br>
**Linux** users usually have all tools already installed by default. **Windows** users should first install [Rtools](http://cran.r-project.org/bin/windows/Rtools/). **Mac** users will need the correct version of Xcode and 'Command Line Tools' for Xcode which depends on the OS X version ([more info](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Mavericks-and-later)) and can be usually installed from App Store. [Here](http://railsapps.github.io/xcode-command-line-tools.html) is a step-by-step guide for installing Xcode 'Command Line Tools' for Yosemite.
```R
# If you don't already have devtools installed
install.packages("devtools")

# Install development version of data.table
library(devtools)
install_github("Rdatatable/data.table", build_vignettes = FALSE)

# Revert back to CRAN version
remove.packages("data.table")         # First remove the current version
install.packages("data.table")        # Then install the CRAN version
```
Problem with `install_github` on Windows? [Solutions](http://stackoverflow.com/search?q=%5Br%5D+install_github+windows+Command+failed)

If you install the latest version from GitHub and start using a new feature, you may have to keep up with updates to ensure that subsequent changes (if any) don't break your code, since it's a development version. When we release to CRAN we are saying that we are happy with the changes and (in general) you can rely on them being there in future. However, if you hit a problem that the development version fixes then it is usually safe to simply upgrade to it. If it doesn't work out, you can very easily revert back to the CRAN version by removing the package and reinstalling (see commands above).