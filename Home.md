*Welcome to the data.table wiki. Feel free to add and edit at will!*  

The R `data.table` package provides an enhanced version of `data.frame` including:
* fast aggregation of large data (e.g. 100GB in RAM, see benchmarks)
* fast ordered joins
* fast add/modify/delete of columns by reference by group using no copies at all
* cells can contain vectors
* fast file reader: `fread()`

However, the main benefit is its natural syntax:<br>
   `DT[where, select|update, by]`<br>
These queries can be chained together just by adding another one on the end:<br>
   `DT[...][...]`

Use the sidebar on the right to navigate.  
NB : We recently moved from R-Forge to GitHub. Some content is still being ironed out.

[[icons/linkedin-16x16.png]]
[ Matt Dowle](http://uk.linkedin.com/pub/matt-dowle/8/435/512)`  `
[[icons/twitter-bird-16x16.png]]
[@MattDowle](https://twitter.com/MattDowle/with_replies)`  `
[[icons/linkedin-16x16.png]]
[ Arun Srinivasan](http://de.linkedin.com/pub/arunkumar-srinivasan/85/b0/34a)`  `
[[icons/twitter-bird-16x16.png]]
[@arun_sriniv](https://twitter.com/arun_sriniv/with_replies)

<a title="web analytics" href="http://statcounter.com/"
target="_blank"><img
src="http://c.statcounter.com/6237851/0/518c93ca/1/"
alt="web analytics" style="border:none;"></a>

