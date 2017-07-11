## **v1.10.4 on CRAN 1 Feb 2017** ` `[Check status](https://cran.r-project.org/package=data.table)
```R
install.packages("data.table")        # install it
library(data.table)                   # load it
example(data.table)                   # run some examples
?data.table                           # read
?fread                                # read
update.packages()                     # keep up to date
```

---
---

## **v1.10.5 in development from GitHub** [![Build Status](https://travis-ci.org/Rdatatable/data.table.svg?branch=master)](https://travis-ci.org/Rdatatable/data.table) [Latest news](https://github.com/Rdatatable/data.table/blob/master/NEWS.md)<br>
**Linux** users usually have all tools already installed by default. **Windows** users should first install [Rtools](http://cran.r-project.org/bin/windows/Rtools/). **Mac** users will need the [correct version](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Mavericks-and-later) of [Xcode Command Line Tools](http://railsapps.github.io/xcode-command-line-tools.html), see [OpenMP below](#openmp-enabled-compiler-for-mac). 

### **Install data.table development version**

From a clean session (make sure data.table package isn't loaded):

```R
remove.packages("data.table")                         # First remove the current version
install.packages("data.table", type = "source",
    repos = "http://Rdatatable.github.io/data.table") # Then install devel version
```

If you would like to revert back to CRAN version, from a clean session, do:

```R
remove.packages("data.table")         # First remove the current version
install.packages("data.table")        # Then reinstall the CRAN version
```

If you install the latest version from GitHub and start using a new feature, you may have to keep up with updates to ensure that subsequent changes (if any) don't break your code, since it's a development version. When we release to CRAN we are saying that we are happy with the changes and (in general) you can rely on them being there in future. However, if you hit a problem that the development version fixes then it is usually safe to simply upgrade to it. If it doesn't work out, you can very easily revert back to the CRAN version by removing the package and reinstalling (see commands above). Please also tell us about any such issues you encounter.

### **Windows binaries**
Windows users are recommended to install the Windows binary .zip for the development version of data.table by downloading the binary compiled during our Windows CI tests. You do not need to have any tools installed to compile it yourself because it has already been compiled for you. Visit [data.table on AppVeyor](https://ci.appveyor.com/project/Rdatatable/data-table). The two job names at the bottom are clickable. Click on the job containing "R_VERSION=release". On the next page, click the ARTIFACTS tab. Scroll down to the bottom and there you should see the `data.table_<ver>.zip` file. Download this .zip file to your Downloads folder.

On Windows, when upgrading any package that uses compiled code, it appears to be important to close all R sessions before upgrading. This releases all locks that Windows holds on dlls. To be really sure, reboot too. Then open a new fresh R session. Some users have a `.Rprofile` file that automatically loads `data.table` whenever any R sessions starts. You probably do not have an `.Rprofile` file but *if* you do, *and* it loads any packages (which themselves might load `data.table`), either temporarily rename `.Rprofile` or pass `--vanilla` when starting R to stop it runnning `.Rprofile`.  Once you have a single fresh R session without data.table loaded, install the `data.table_<ver>.zip` file you downloaded using the menu in the R GUI that you use, or type the following command : 

```r
install.packages("data.table_<ver>.zip", repos=NULL)
```

To test your installation : 

```r
require(data.table)
test.data.table()
```

If `test.data.table()` fails then you know the installation has not worked properly. Typical problems on Windows involve functions missing or parameters mismatching. These problems can result in a crash. Reboot your Windows machine to clear all dll locks and try again. `test.data.table()` is a reliable way to test your installation. The full suite of over 5,000 tests runs locally on your machine and should not take more than 2 minutes.

### **OpenMP enabled compiler for Mac**
Mac users will also additionally need OpenMP enabled compiler, but currently El Capitan v10.11.4 comes installed with *clang*, which is not.

First, ensure that you have command line tools installed. **Do NOT skip** this step. It is essential. See https://github.com/Rdatatable/data.table/issues/1692. From the terminal, type:

```bash
xcode-select --install
```

If you get an error message: `xcode-select: error: command line tools are already installed, use "Software Update" to install updates`, then you already have command line tools and can proceed to the next step. Else please follow the onscreen instructions and install it first.

Then, install [homebrew](http://brew.sh/) if you have not already. After that, we can install the OpenMP enabled `clang` from the terminal by typing:

```bash
# update: seems like this installs clang with openmp support, 
# as pointed out by @botanize in #1817
brew update && brew install llvm
```
Following that add these lines to the file `~/.R/Makevars` using your favourite text editor. It's likely you need to create the `.R` directory and the file `Makevars` in it if it doesn't already exist. 

```bash
CC=/usr/local/opt/llvm/bin/clang -fopenmp
CXX=/usr/local/opt/llvm/bin/clang++
# -O3 should be faster than -O2 (default) level optimisation ..
CFLAGS=-g -O3 -Wall -pedantic -std=gnu99 -mtune=native -pipe
CXXFLAGS=-g -O3 -Wall -pedantic -std=c++11 -mtune=native -pipe
LDFLAGS=-L/usr/local/opt/gettext/lib -L/usr/local/opt/llvm/lib -Wl,-rpath,/usr/local/opt/llvm/lib
CPPFLAGS=-I/usr/local/opt/gettext/include -I/usr/local/opt/llvm/include
```

Save and close the file. Then you should be all set on Mac. *The `-fopenmp` tag on `CC` line might cause compile problems for other packages, notably `stringi`. Simply remove -fopenmp after compiling `data.table`.*

Installing R via homebrew might cause additional problems during installation and is not recommended.

#### **Why we recommend `install.packages` above rather than `devtools::install_github`**

This way you fetch the last version pushed to master which also passed full tests on a clean instance. This protects you from pulling master if it happens to be in a broken state. `devtools` always pulls master even if a recent push is failing tests. To do that for some reason (e.g. if we've just pushed a fix and you can't wait 15 mins for tests to complete, or if [Travis checks](https://travis-ci.org/Rdatatable/data.table) themselves are not running):<br>
 `library(devtools)`<br>`install_github("Rdatatable/data.table", build_vignettes=FALSE)`