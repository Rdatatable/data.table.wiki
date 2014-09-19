The R `data.table` package provides an enhanced version of `data.frame` including:
* fast aggregation of large data (e.g. 100GB in RAM, see benchmarks)
* fast ordered joins
* fast add/modify/delete of columns by reference by group using no copies at all
* cells can contain vectors
* fast file reader: `fread()`

However, the main benefit is its natural syntax:<br>
` ` `DT[where, select|update, by]`<br>
These queries can be chained together just by adding another one on the end:<br>
` ` `DT[...][...]`

NB : We recently moved from R-Forge to GitHub. Some content is still being ironed out.

<a title="web analytics" href="http://statcounter.com/"
target="_blank"><img
src="http://c.statcounter.com/6237851/0/518c93ca/1/"
alt="web analytics" style="border:none;"></a>

