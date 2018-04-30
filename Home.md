<table>
<td>
  <a   href="http://hexb.in/">
<!–– was: https://www.stickermule.com/marketplace/16249-r-data-dot-table -->
<!-- StickerMule stopped their marketplace: https://twitter.com/stickermule/status/949453815228416001 -->
  <img  src="https://github.com/Rdatatable/data.table/wiki/icons/sticker.png"></a>
</td>
<td>
  <a   href="http://cran.r-project.org/package=data.table">
  <img  src="http://www.r-pkg.org/badges/version/data.table"></a>

  <a   href="http://codecov.io/github/Rdatatable/data.table?branch=master">
  <img  src="http://codecov.io/github/Rdatatable/data.table/coverage.svg?branch=master"></a>

  <a   href="https://www.rdocumentation.org/trends">
  <img  src="http://cranlogs.r-pkg.org/badges/data.table"></a>

  <a   href="http://depsy.org/package/r/data.table">
  <img  src="http://depsy.org/api/package/cran/data.table/badge.svg"]</a>
<br>
  <a   href="https://github.com/Rdatatable/data.table/blob/master/NEWS.md">
  <img  src="https://img.shields.io/badge/devel-1.10.5-brightgreen.svg"></a>
  &nbsp; Linux/Mac: 
  <a   href="https://travis-ci.org/Rdatatable/data.table">
  <img  src="https://travis-ci.org/Rdatatable/data.table.svg?branch=master"></a>
  &nbsp; Windows:
  <a   href="https://ci.appveyor.com/project/Rdatatable/data-table">
  <img  src="https://ci.appveyor.com/api/projects/status/kayjdh5qtgymhoxr/branch/master?svg=true"></a>
<br>
  <strong><a href="https://github.com/Rdatatable/data.table/blob/master/NEWS.md">NEWS</a></strong>
  &nbsp; &nbsp;
<br>
  <strong>Apr 2018 R 3.5.0 Solution: </strong><a href="https://stackoverflow.com/a/50031325/403310">data.table package in R 3.5 does not install</a>
  &nbsp; &nbsp;
<br>
</td>
</table>

`data.table` is one of the 9,800 add-on packages for the programming language [R](https://www.r-project.org/about.html) which is popular in [these fields](http://www.maths.lancs.ac.uk/~rowlings/R/TaskViews/). It provides a high-performance version of base R's `data.frame` with syntax and feature enhancements for ease of use, convenience and programming speed.

[![](/Rdatatable/data.table/wiki/pictures/USTV.png)](http://blog.revolutionanalytics.com/2016/12/food-inspection-forecasting.html) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
[![](/Rdatatable/data.table/wiki/pictures/origins.png)](http://datascience.la/matt-dowles-data-table-talk-from-user-2014/)<br>

[![](/Rdatatable/data.table/wiki/pictures/kaggle.png)](https://www.kaggle.com/titericz/outbrain-click-prediction/giba1-data-table-is-cool-lb-0-63714/code)<br>

[![](/Rdatatable/data.table/wiki/pictures/kaggle2.png)](https://ttvand.github.io/Winning-approach-of-the-Facebook-V-Kaggle-competition/)

[![](/Rdatatable/data.table/wiki/pictures/syntax1.jpg)](https://github.com/Rdatatable/data.table/wiki/talks/ArunSrinivasanSatRdaysBudapest2016.pdf)<br>
[![](/Rdatatable/data.table/wiki/pictures/syntax2.jpg)](https://youtu.be/Z0gZuh5xsuo?t=12s)

These queries can be **chained** together just by adding another one on the end:<br>
&nbsp; &nbsp; &nbsp; `DT[...][...]`<br>
See **data.table compared to dplyr** on [Stack Overflow](http://stackoverflow.com/questions/21435339/data-table-vs-dplyr-can-one-do-something-well-the-other-cant-or-does-poorly) and [Quora](https://www.quora.com/Which-is-better-to-use-for-data-manipulation-dplyr-package-or-data-table-library).

Other features include : 

* **fast and friendly delimited file reader**: [`?fread`](http://www.rdocumentation.org/packages/data.table/functions/fread). It accepts system commands directly (such as `grep` and `gunzip`), has other [convenience features for _small_ data](https://github.com/Rdatatable/data.table/wiki/Convenience-features-of-fread) and is now **parallelized** in dev (announced [here](https://github.com/Rdatatable/data.table/wiki/talks/BARUG_201704_ParallelFread.pdf)).
* **fast and parallelized file writer**: [`?fwrite`](http://www.rdocumentation.org/packages/data.table/functions/fwrite) announced [here](http://blog.h2o.ai/2016/04/fast-csv-writing-for-r/) and on CRAN in Nov 2016.
* **parallelized row subsets** - See [this benchmark for timings](https://github.com/Rdatatable/data.table/issues/1660#issuecomment-212142342)
* fast **aggregation** of large data; e.g. 100GB in RAM (see [[benchmarks|Benchmarks : Grouping]] on up to **two billion rows**)
* fast add/update/delete columns **by reference** by group using no copies at all
* fast **ordered joins**; e.g. rolling forwards, backwards, nearest and limited staleness
* fast **[overlapping range joins](talks/EARL2014_OverlapRangeJoin_Arun.pdf)**; similar to `findOverlaps` function from IRanges/GenomicRanges Bioconductor packages, but not limited to genomic (integer) intervals.
* fast **non-equi** (or conditional) joins, i.e., joins using operators `>, >=, <, <=` as well, available from v1.9.8+
* a fast **primary ordered index**; e.g. `setkey(DT,col1,col2)`
* **automatic secondary indexing**; e.g. `DT[col==val,]` and `DT[col %in% vals,]`
* fast and memory efficient combined join and group by; **`by=.EACHI`**
* fast reshape2 methods (**dcast** and **melt**) without needing reshape2 and its dependency chain installed or loaded
* group summary results may be many rows (e.g. **first and last row by group**) and each cell value may itself be a vector/object/function (e.g. **unique ids by group as a list column of varying length vectors** - this is pretty printed with commas)
* special symbols built-in for convenience and raw speed by avoiding the overhead of function calls: **[`.N`, `.SD`, `.I`, `.GRP` and `.BY`](https://www.rdocumentation.org/packages/data.table/versions/1.10.0/topics/special-symbols)**
* **any R function from any R package** can be used in queries not just the subset of functions made available by a database backend
* has **[no dependencies](https://en.wikipedia.org/wiki/Dependency_hell)** at all other than base R itself, for simpler production/maintenance
* the R dependency is **as old as possible for as long as possible** and we test against that version; e.g., v1.9.8 released on 25-Nov-2016 bumped the dependency up from 4.5 year old R 2.14.0 to 3 year old R 3.0.0.

Version 1.0 was released to CRAN in 2006. In June 2014 we moved from R-Forge to GitHub.

[![](/Rdatatable/data.table/wiki/pictures/birthday.png)](https://twitter.com/MattDowle/status/720872742933831680)

Guidelines for filing issues / pull requests: [Contribution Guidelines](https://github.com/Rdatatable/data.table/wiki/Contributing).

As of 30 Dec 2016, data.table was the **3rd** largest [Stack Overflow](http://stackoverflow.com/questions/tagged/data.table) tag about an R package, the **8th** [most starred](http://www.r-pkg.org/starred) R package on GitHub, had **321** [CRAN](http://www.maths.lancs.ac.uk/~rowlings/R/TaskViews/) and [Bioconductor](http://www.bioconductor.org/) packages using it and was the **#1** [most directly downloaded](https://www.rdocumentation.org/trends) R package on RStudio's CRAN mirror.<br>
<table>
<td valign="top">
  <a   href="http://stackoverflow.com/questions/tagged/data.table">
  <img  src="https://github.com/Rdatatable/data.table/wiki/pictures/DTtag.png"></a>
</td>
<td valign="top">
  <a   href="http://www.r-pkg.org/starred">
  <img  src="https://github.com/Rdatatable/data.table/wiki/pictures/moststarred.png"></a>
</td>
<td>
  <a   href="https://www.rdocumentation.org/trends">
  <img  src="https://github.com/Rdatatable/data.table/wiki/pictures/mostdirectlydownloaded.png"></a>
</td>
</table>