**Last version released to CRAN** ` `[check status](http://cran.r-project.org/web/checks/check_results_data.table.html)
```R
install.packages("data.table")        # install it
library(data.table)                   # load it
example(data.table)                   # run some examples
?data.table                           # read
update.packages()                     # keep up to date
```
**Latest development version from GitHub** [![Build Status](https://travis-ci.org/Rdatatable/data.table.svg?branch=master)](https://travis-ci.org/Rdatatable/data.table) [Latest news](https://github.com/Rdatatable/data.table) (click and scroll down)<br>
NB: Windows users should first install [Rtools](http://cran.r-project.org/bin/windows/Rtools/).  
```R
require(devtools)
install_github("Rdatatable/data.table",  build_vignettes = FALSE)

remove.packages("data.table")         # revert back to CRAN
install.packages("data.table")
```
[Solutions to problems with `install_github` on Windows.](http://stackoverflow.com/search?q=%5Br%5D+install_github+windows+Command+failed)