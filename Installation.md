**Last version released to CRAN**
```R
install.packages("data.table")            # install it
require(data.table)                       # load it
example(data.table)                       # run some examples
?data.table                               # read
update.packages()                         # keep up to date
```
**Try latest development version from GitHub**<br>
NB: Windows users should first install [Rtools](http://cran.r-project.org/bin/windows/Rtools/).  
[Solutions to problems with `install_github` on Windows.](http://stackoverflow.com/search?q=%5Br%5D+install_github+windows+Command+failed)

```R
require(devtools)
install_github("Rdatatable/data.table",  build_vignettes = FALSE)

remove.packages("data.table")             # revert to CRAN
install.packages("data.table")
```
