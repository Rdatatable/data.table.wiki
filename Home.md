The R `data.table` package provides an enhanced version of `data.frame` including:
* fast **aggregation** of large data; e.g. 100GB in RAM (see [[benchmarks|Benchmarks : Grouping]] on two billion rows)
* fast **ordered joins**; e.g. rolling forwards, backwards, nearest and limited staleness
* fast **[overlapping range joins](talks/EARL2014_OverlapRangeJoin_Arun.pdf)**; e.g. GenomicRanges
* fast add/modify/delete of columns **by reference** by group using no copies at all
* cells may themselves be vectors/objects/functions; i.e. **list columns**
* **fast and friendly file reader**: [fread](http://www.rdocumentation.org/packages/data.table/functions/fread)

It has a **natural syntax**:<br>
` ` `DT[where, select|update, by]`<br>
These queries can be **chained** together just by adding another one on the end:<br>
` ` `DT[...][...]`

NB : We moved from R-Forge to GitHub in June 2014. Commit and issue history was imported.

<a title="web analytics" href="http://statcounter.com/"
target="_blank"><img
src="http://c.statcounter.com/6237851/0/518c93ca/1/"
alt="web analytics" style="border:none;"></a>

