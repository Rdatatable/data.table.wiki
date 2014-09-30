**Last version released to CRAN** ` `[Check status](http://cran.r-project.org/web/checks/check_results_data.table.html)
```R
install.packages("data.table")        # install it
library(data.table)                   # load it
example(data.table)                   # run some examples
?data.table                           # read
update.packages()                     # keep up to date
```
**Latest development version from GitHub** [![Build Status](https://travis-ci.org/Rdatatable/data.table.svg?branch=master)](https://travis-ci.org/Rdatatable/data.table) [Latest news](https://github.com/Rdatatable/data.table)<br>
NB: Windows users should first install [Rtools](http://cran.r-project.org/bin/windows/Rtools/).  
```R
require(devtools)
install_github("Rdatatable/data.table",  build_vignettes = FALSE)

remove.packages("data.table")         # revert back to CRAN
install.packages("data.table")
```
[Solutions to problems with `install_github` on Windows.](http://stackoverflow.com/search?q=%5Br%5D+install_github+windows+Command+failed)

If you install the latest version from GitHub and start using a new feature, you may sometimes find it is subsequently changed and your new code breaks. When we release to CRAN we are saying that we are happy with the changes and (in general) you can rely on them being there in future.  However, if you hit a problem that the development version fixes, then it is usually safe to simply upgrade to it. If it doesn't work out, you can very easily revert back to the CRAN version by removing the package and reinstalling (see commands above).