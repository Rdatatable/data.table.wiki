**Last version released to CRAN**
```
install.packages("data.table")                # install it
require(data.table)                           # load it
example(data.table)                           # run some examples
update.packages()                             # keep up to date
```
<br>
**Try latest development version from GitHub**<br>
NB: Windows users should first install Rtools from <http://cran.r-project.org/bin/windows/Rtools/>
```
require(devtools)
install_github("Rdatatable/data.table")

install_github("Rdatatable/data.table",       # if you get pdflatex or
               build_vignettes = FALSE)       # texi2dvi errors

remove.packages("data.table")                 # revert to last
install.packages("data.table")                # version on CRAN
```

