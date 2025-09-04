These articles either focus on data.table (**bold**) or mention/use it (perhaps only briefly and you may need to search the article for "data.table"), ordered by date. If you know of an article that may be of interest to others, please add it here (**). You can also search all articles from the R blogosphere since c. 2009 on <http://www.r-bloggers.com/>. There is no filter applied: if the article exists and mentions data.table, positively or negatively, it is included on this page. **Please watch out for benchmarks measured in milliseconds.** Comparisons on such small scales often do not hold when scaled up to larger data because, for example, they over-represent call overhead and/or the dataset is so small it fits in CPU cache. A test repetition count (e.g. `ntimes=`) of 5 or more is often an indication that the test data size is too small. Please check that `setkey()` has been used and its time reported separately. Tutorials, slides and videos are over on the [Videos & Slides](https://github.com/Rdatatable/data.table/wiki/Presentations) page.

(**) all pages on this wiki have no write restrictions. You are encouraged to change content in this wiki yourself as you see fit. Changes will go live immediately with no oversight by any project member. If you spot any abuse, please check the edit history to see who made the edit and please inform us.

Link | Title | Author
---- | ----- | ------
[2025.09](https://book.utilitr.org/03_Fiches_thematiques/Fiche_datatable.html) | Manipuler des données avec data.table | [Pierre-Yves Berrard, Lino Galiana et Olivier Meslin](https://book.utilitr.org/01_R_Insee/presentation_utilitr.html#contributeurs-du-projet)
[2025.05](https://arelbundock.com/posts/dt_tb_df/index.html) | Syntax conversion: data.table vs. base vs. dplyr | [Vincent Arel-Bundock](https://github.com/vincentarelbundock)
[2024.11](https://stata2r.github.io/data_table/) | Data wrangling with data.table | Stata2R: [Kyle Butts](https://github.com/kylebutts), [Nick Huntington-Klein](https://github.com/NickCH-K), and [Grant McDermott](https://github.com/grantmcdermott)
[2024.11](https://dataframes.juliadata.org/stable/man/comparisons/#Comparison-with-the-R-package-data.table) | Julia `DataFrames.jl` comparison with `data.table` | authors of `DataFrames.jl` docs
[2024.11](https://anirban166.github.io/data%20table/data.table.threads/) | data.table.threads | Anirban Chetia
[2024.10](https://rdatatable-community.github.io/The-Raft/posts/2024-10-17-duckdb_polars_reshape-toby_hocking/) | Comparing `data.table` reshape to `duckdb` and `polars` | Toby Dylan Hocking
[2024.10](https://roald-arboel.com/blog/posts/2024/10/03/Benchmark-rolling/) | Benchmarking rolling window functions in R | Mikkel Roald-Arbøl
[2024.09](https://anirban166.github.io/data%20table/Mutation%20Testing/) | Mutation testing for `data.table` | Anirban Chetia
[2024.08](https://tdhock.github.io/blog/2024/collapse-reshape/) | Collapse reshape benchmark | Toby Dylan Hocking
[2024.07](https://tdhock.github.io/blog/2024/atime-showProgress/) | Benchmarking a change in data.table | Toby Dylan Hocking
[2024.06](https://joshhwuu.github.io/) | data.table for the Google Summer of Code 2024 (Joshua Wu) | Joshua Wu
[2024.02](https://rdatatable-community.github.io/The-Raft/posts/2024-02-18-dt_particularities-toby_hocking/) | Column assignment and reference semantics in `data.table` | Toby Dylan Hocking
[2024.02](https://anirban166.github.io/data%20table/) | NSF project activities | Anirban Chetia
[2024.02](https://johnmackintosh.net/blog/2024-02-05-dt-programming/) | new programming with data.table | John MacKintosh
[2024.02](https://johnmackintosh.net/blog/2024-02-03-more-dot-I/) | more .I in data.table | John MacKintosh
[2024.01](https://johnmackintosh.net/blog/2024-01-03-dot-I/) | .I in data.table | John MacKintosh
[2024.01](https://tdhock.github.io/blog/2024/reshape-performance/) | Reshape performance comparison | Toby Dylan Hocking
[2023.12](https://tdhock.github.io/blog/2023/df-partial-match/) | Comparing data table to frame for row subset | Toby Dylan Hocking
[2023.12](https://www.johnmackintosh.net/blog/2023-12-22-non-equi-joins/) | non-equi joins in data.table | John MacKintosh
[2023.11](https://onlinelibrary.wiley.com/doi/full/10.1111/test.12361) | Some pedagogical elements of computer programming for data science: A comparison of three approaches to teaching the R language | [David Shilane](https://onlinelibrary.wiley.com/authored-by/Shilane/David), [Nicole Di Crecchio](https://onlinelibrary.wiley.com/authored-by/Di+Crecchio/Nicole), [Nicole L. Lorenzetti](https://onlinelibrary.wiley.com/authored-by/Lorenzetti/Nicole+L.)
[2023.11](https://tdhock.github.io/blog/2023/dt-cran-diffs/)| data.table CRAN diffs: Verifying consistency between CRAN and github | Toby Dylan Hocking
[2023.10](https://tdhock.github.io/blog/2023/dt-atime-figures/)| data.table asymptotic timings| Toby Dylan Hocking
[2023.03](https://ieeexplore.ieee.org/document/10099092) | A Coding Translation to Increase the Efficiency of Programmatic Data Analyses | David Shilane
[2023.02](https://www.johnmackintosh.net/blog/2023-02-20-tidydt-pivot/) | Pivoting data in R with tidyr and data.table | John MacKintosh
[2022.11](https://www.tidyverse.org/blog/2022/11/dplyr-1-1-0-is-coming-soon/) | dplyr 1.1.0 is coming soon | Davis Vaughan
[2022.11](https://redwallanalytics.com/2022/11/27/setting-up-and-exploring-a-larger-than-memory-arrow-table/) | Handling larger than memory data with {arrow} and {duckdb} | David Lucey
[2022.11](https://tdhock.github.io/blog/2022/release-history/) | R Package Release History: Extracting and plotting data from CRAN web site| Toby Dylan Hocking
[2022.10](https://blog.rwhitedwarf.com/post/comparison_dplyr_vs_base_r/) | Efficiency comparison of dplyr and tidyr functions vs base R | Manuel Teodoro Tenango
[2022.08](https://www.johnmackintosh.net/blog/2022-08-30-lapply/) | modifying columns in datatable with lapply | John MacKintosh
[2022.08](https://www.rdatagen.net/post/2022-08-09-simulating-data-from-a-non-linear-function-by-specifying-some-points-on-the-curve/) | Simulating data from a non-linear function by specifying a handful of points | Keith Goldfeld
[2022.06](https://tshafer.com/blog/2022/06/timing-data-table-ops) | Timing data.table Operations | Thomas Shafer
[2022.06](https://tshafer.com/blog/2022/06/shuffling-columns-data-table) | Shuffling Columns With data.table | Thomas Shafer
[2022.06](https://statisticaloddsandends.wordpress.com/2022/06/04/a-quirk-when-using-data-table/) | A quirk when using data.table? | Kenneth Tay
[2022.05](https://tomaztsql.wordpress.com/2022/05/08/comparing-performances-of-csv-to-rds-parquet-and-feather-data-types/) | Comparing performances of CSV to RDS, Parquet, and Feather file formats in R | Tomaž Kaštrun
[2022.04](https://redwallanalytics.com/2022/04/21/loading-a-large-messy-csv-using-data-table-fread-with-cli-tools/) | Loading a large, messy csv using data.table fread with cli tools | David Lucey
[2022.04](https://matloff.wordpress.com/2022/04/02/greatly-revised-edition-of-tidyverse-skeptic/) | Greatly revised edition of tidyverse skeptic<br><sub>Original 2019.07 below: Ctrl-F "matloff"</sub> | Norm Matloff
[2022.03](https://philipppro.github.io/shiny_fast/) | Shiny: Fast Data Loading with fst | Philipp Probst
[2021.12](https://nhsrcommunity.com/blog/optimising-dplyr/) | Optimising dplyr | Tom Jemmett
[2021.11](https://blog.rmhogervorst.nl/blog/2021/11/08/should-i-move-to-a-database/) | Should I Move to a Database? | Roel M. Hogervorst
[2021.10](https://medium.datadriveninvestor.com/most-starred-and-forked-github-repos-for-r-in-data-science-fb87a54d2a6a) | Most Starred and Forked GitHub Repos for Data Science and R | Kenneth Leung
[2021.10](https://www.johnmackintosh.net/blog/2021-10-05-fwf/) | fwf without the faff | John MacKintosh
[2021.10](https://www.jhelvy.com/posts/2021-10-19-monte-carlo-bridge-game/) | Simulating the Squid Game bridge scene in R | John Paul Helveston
[2021.09](https://johnmackintosh.net/blog/2021-09-17-hotel-occupancy/) | Calculating hotel occupancy with R | John MacKintosh
[2021.08](https://redwallanalytics.com/2021/08/29/exploring-stock-market-listing-mortality-since-1986/) | Exploring Stock Market Listing Mortality since 1986 | David Lucey
[2021.08](https://sebkrantz.github.io/Rblog/2021/08/13/fastverse/) | Introducing the fastverse: An Extensible Suite of High-Performance and Low-Dependency Packages for Statistical Computing and Data Manipulation | Sebastian Krantz
[2021.08](https://johnmackintosh.net/blog/2021-08-12-well-well-well-my-excel/) | Well Well Well My Excel | John MacKintosh
[2021.08](https://johnmackintosh.net/blog/2021-08-09-code-redux-with-dplyr-and-datatable/) | Cutting down code in dplyr and data.table | John MacKintosh
[2021.08](https://www.inwt-statistics.com/read-blog/code-performance-in-r-working-with-large-datasets.html) | Code performance in R: Working with large datasets | Mira Céline Klein
[2021.07](https://novyden.blogspot.com/2021/07/time-travel-with-py-datatable-10.html) | Time Travel with py datatable 1.0 | Gregory Kanevsky
[2021.06](https://hutsons-hacks.info/dtplyr-easier-data-table-for-dplyr-users) | DTPlyr – easier data.table for DPLYR users | Gary Hutson
[2021.06](https://tdhock.github.io/blog/2021/missing-list-element/) | Stress testing reshape operations on list columns | Toby Dylan Hocking
[2021.06](https://journal.r-project.org/archive/2021/RJ-2021-029/RJ-2021-029.pdf) | Wide-to-tall Data Reshaping Using Regular Expressions and the nc Package | Toby Dylan Hocking
[2021.05](https://tdhock.github.io/blog/2021/data-reshape-viz-update/) | Update about data reshaping and visualization in R and python | Toby Dylan Hocking
[2021.05](https://www.youtube.com/watch?v=_zu2GfDZqYo) | Hamburg RUG: A professional trading research system in R | Daniel Brandt
[2021.05](https://eliocamp.github.io/codigo-r/en/2021/05/r-pipa-nativa/) | The new R pipe | Elio Campitelli
[2021.04](https://predictivehacks.com/10-tips-and-tricks-for-data-scientists-vol-6/) | 10 Tips And Tricks For Data Scientists Vol.6 | George Pipis
[2021.04](https://www.business-science.io/code-tools/2021/04/13/dtplyr-datatable-dplyr-backend.html) | Not data.table vs dplyr... data.table + dplyr! | Matt Dancho
[2021.03](https://johnmackintosh.com/2021-03-22-some-data-table-tips/) | Some data.table tips | John MacKintosh
[2021.03](https://hutsons-hacks.info/data-table-everything-you-need-to-know-to-get-you-started-in-r) | Data.Table – everything you need to know to get you started in R | Gary Hutson
[2021.02](https://www.ritchievink.com/blog/2021/02/28/i-wrote-one-of-the-fastest-dataframe-libraries/) | I wrote one of the fastest DataFrame libraries [(hacker news)](https://news.ycombinator.com/item?id=26451894) | Ritchie Vink
[2021.02](https://themockup.blog/posts/2021-02-13-joins-vs-casewhen-speed-and-memory-tradeoffs/) | Joins vs case whens - speed and memory tradeoffs | Thomas Mock
[2021.02](https://selbydavid.com/2021/02/13/joins/) | The unequalled joy of non-equi joins | David Selby
[2021.02](https://ursalabs.org/blog/2021-r-benchmarks-part-1/) | Measuring and Monitoring Arrow's Performance: Some Updated R Benchmarks [(response)](https://twitter.com/MattDowle/status/1360624656168976386) | Jonathan Keane & Neal Richardson
[2021.02](https://rstudio.com/resources/rstudioglobal-2021/bigger-data-with-ease-using-apache-arrow/) | Bigger Data With Ease Using Apache Arrow, [(response)](https://twitter.com/MattDowle/status/1357866080220422144) [(rebuttal)](https://twitter.com/MattDowle/status/1360073970498875394) | Neal Richardson
[2021.01](https://sebkrantz.github.io/Rblog/2021/01/09/advanced-data-aggregation/) | Fast and Easy Aggregation of Multi-Type and Survey Data in R | Sebastian Krantz
[2021.01](http://www.mbel.io/2021/01/18/how-to-create-a-stock-screener/) | How to create a stock screener | Martin Bel
[2020.12](https://github.com/shrektan/you-only-need-library-data.table/raw/main/你只需要library(data.table).pdf) |  You only need `library(data.table)` / 你只需要`library(data.table)` (in Chinese) | Xianying Tan (@shrektan)
[2020.11](https://martinctc.github.io/blog/comparing-common-operations-in-dplyr-and-data.table/) | Comparing Common Operations in dplyr and data.table | Martin Chan
[2020.11](https://scitilab.com/post_data/non_equi_joins/2020_11_17_non_equi_merge/) | non-equi merge in data.table and epidemiology | Denis Mongin
[2020.10](https://www.infoworld.com/article/3575086/the-ultimate-r-datatable-cheat-sheet.html) | The ultimate R data.table cheat sheet | Sharon Machlis
[2020.10](https://rfriend.tistory.com/557) | What is R data.table and Why is R data.table? (In Korean, 한국어) | HongDon Lee
[2020.10](https://johnmackintosh.net/blog/2020-08-11-quick-hit/) | Solving small problems with data.table | John MacKintosh
[2020.10](https://www.business-science.io/code-tools/2020/10/30/python-and-r-exploring-data.html) | Python and R – Part 1: Exploring Data with Datatable | David Lucey
[2020.10](https://tonyelhabr.rbind.io/post/decomposition-smoothing-soccer/) | Decomposition and Smoothing with data.table, reticulate, and spatstat | Tony ElHabr
[2020.09](https://predictivehacks.com/the-fastest-way-to-read-and-write-file-in-r/) | The Fastest Way To Read And Write Files In R | George Pipis
[2020.09](https://ropensci.org/blog/2020/09/22/treedata.table/) | The treedata.table Package | April Wright, Cristian Román-Palacios, Josef Uyeda
[2020.09](https://www.brodrigues.co/blog/2020-09-05-tidytable/) | Gotta go fast with "{tidytable}" | Bruno Rodrigues
[2020.09](https://shrishtivaish-rblogs.netlify.app/2020/09/task-1-retail-strategy-and-analytics/) | Task 2 - Retail Strategy and Analytics | Shrishti Vaish
[2020.08](https://johnmackintosh.com/2020-08-11-short-problems/) | Solving small data problems with data.table | John MacKintosh
[2020.08](https://samukweku.github.io/data-wrangling-blog/notebooks/Replicating-SD-in-python-datatable.html) | Replicating .SD in Python Datatable | Samuel Oranyeli
[**2020.08**](https://speakerdeck.com/s_uryu/datatable1130) | Let's Learn `data.table` (日本語) | Uryu Shinya
[2020.08](https://ryo-n7.github.io/2020-08-03-tokyoR-87-roundup/) | 87th TokyoR Meetup Roundup: {data.table}, Bioconductor, & more! | Ryo Nakagawara
[**2020.07**](https://www.infoworld.com/article/3566384/5-handy-options-in-r-datatables-fread.html) | 5 handy options in R data.table’s fread | Sharon Machlis
[2020.07](https://grantmcdermott.com/2020/07/02/even-more-reshape/) | Even more reshape benchmarks | Grant McDermott
[2020.07](https://bensstats.wordpress.com/2020/07/20/rvspython-2-pivoting-data-from-long-to-wide-form/) | RvsPython #2: Pivoting Data From Long to Wide Form | Benjamin Smith
[2020.06](https://atrebas.github.io/post/2020-06-17-datatable-introduction/) | A gentle introduction to data.table | @atrebas
[2020.06](https://grantmcdermott.com/reshape-benchmarks/) | Reshape benchmarks | Grant McDermott
[2020.06](https://samukweku.github.io/data-wrangling-blog/notebooks/Selecting-and-Grouping-Data-with-Python-Datatable.html) | Selecting and Grouping Data with Python Datatable | Samuel Oranyeli
[2020.05](https://iyarlin.github.io/2020/05/26/dtplyr_benchmarks/) | dtplyr speed benchmarks | Iyar Lin
[2020.05](https://gallery.rcpp.org//articles/creating-a-datatable-in-rcpp/) | Creating a data.table from C++ | David Zimmermann, Leonardo Silvestri, Dirk Eddelbuettel
[2020.04](https://tdhock.github.io/blog/2020/data-manipulation/) | Data manipulation libraries: Translating between data.table, pandas, dplyr | Toby Dylan Hocking
[2020.04](https://johnmackintosh.net/blog/2020-04-04-fast-flexible-census-tables/) | patientcounter | John MacKintosh
[2020.04](https://hope-data-science.github.io/tidyft/articles/Introduction.html) | Fastest data operations with least memory in tidy syntax| Tian-Yuan Huang
[2020.04](http://www.deeplytrivial.com/2020/04/w-is-for-write-and-read-data-fast.html) | W is for Write and Read Data – Fast | Sara Locatelli
[2020.03](https://hope-data-science.github.io/tidyfst/articles/english_tutorial.html) | Use data.table the tidy way: An ultimate tutorial of tidyfst | Tian-Yuan Huang
[**2020.03**](https://www.infoworld.com/article/3530348/r-datatable-symbols-and-operators-you-should-know.html) | R data.table symbols and operators you should know | Sharon Machlis
[2020.03](https://linogaliana.netlify.app/post/datatable/datatable-nse/) | Variable name in functions, it's easy with datatable | Lino Galiana
[2020.02](https://developer.r-project.org/Blog/public/2020/02/16/stringsasfactors/) | stringsAsFactors | Kurt Hornik
[**2020.01**](https://johnmackintosh.com/2020-01-27-flexible-datatable-functions/) | Programming with data.table | John MacKintosh
[**2020.01**](https://towardsdatascience.com/blazing-fast-data-wrangling-with-r-data-table-de5045cc4b4d) | Blazing Fast Data Wrangling With R data.table | Thu Vu
[2020.01](https://win-vector.com/2020/01/02/new-timings-for-a-grouped-in-place-aggregation-task/) | New Timings for a Grouped In-Place Aggregation Task | John Mount
[2020.01](https://wetlandscapes.com/blog/a-comparison-of-r-dialects/#functional-programming-iterators-an-alternative-to-imperative-loops) | Base R, the tidyverse, and data.table: a comparison of R dialects to wrangle your data | Jason Mercer
[2019.12](https://jozef.io/r920-christmas-praise-2019/) | 4 great free tools that can make your R work more efficient, reproducible and robust | Jozef Hajnala
[2019.12](https://blog.ephorie.de/why-i-dont-use-the-tidyverse#comment-9072) | Why I don’t use the Tidyverse | Holger K. von Jouanne-Diedrich
[2019.11](https://www.tidyverse.org/blog/2019/11/dtplyr-1-0-0/) | dtplyr 1.0.0 | Hadley Wickham
[2019.10](http://lashl.ee/post/using-ggplot2-inside-data-table/) | Using ggplot2 Inside data.table | John Lashlee
[2019.10](https://tysonbarrett.com//jekyll/update/2019/10/16/filter_mutate_keep/) | Fast and Readable 'If Else' in R | Tysson Barrett
[2019.10](https://tysonbarrett.com//jekyll/update/2019/10/11/speed_of_joins/) | Data Joins: Speed and Efficiency of dplyr and data.table | Tysson Barrett
[2019.10](https://tysonbarrett.com//jekyll/update/2019/10/06/datatable_memory/) | Comparing Efficiency and Speed of `data.table`: Adding variables, filtering rows, and summarizing by group | Tysson Barrett
[2019.10](https://ursalabs.org/blog/2019-10-columnar-perf/) | Columnar File Performance Check-in for Python and R: Parquet, Feather, and FST | Wes McKinney
[2019.09](https://nathaneastwood.github.io/2019/09/14/selecting-the-max-value-from-each-group-a-case-study-data.table/) | Selecting the max value from each group, a case study: data.table |  Nathan Eastwood
[2019.09](https://www.meganstodel.com/posts/fringe-sentiment-1/) | Sentiment analysis at the Fringe, part 1 |  Megan Stodel
[2019.09](https://www.brodrigues.co/blog/2019-09-03-disk_frame/) | {disk.frame} is epic |  Bruno Rodrigues
[2019.08](https://data.nozav.org/post/2019-r-data-frame-benchmark/) | A shallow benchmark of R data frame export/import methods | Julien Barnier
[2019.08](https://www.mango-solutions.com/blog/the-r-factor) | The R Factor | Owen Jones
[2019.08](https://www.brodieg.com/2019/08/22/hydra-loose-ends/) | Hydra Chronicles, Part V: Loose Ends | Brodie Gaslam
[2019.08](https://quinnj.home.blog/2019/08/24/everyones-favorite-blogpost-csv-benchmarks/) | Everyone’s Favorite Blogpost: CSV Benchmarks | Jacob Quinn
[2019.08](https://nathaneastwood.github.io/2019/08/18/no-visible-binding-for-global-variable/) | No visible binding for global variable | Nathan Eastwood
[2019.08](https://www.remixinstitute.com/blog/why-machine-learning-is-more-practical-than-time-series-in-the-real-world/) | Why Machine Learning is more Practical than Econometrics in the Real World | Adrian Antico
[2019.08](https://qz.com/1661487/hadley-wickham-on-the-future-of-r-python-and-the-tidyverse/) | What’s next for the popular programming language R? | Dan Kopf
[2019.08](https://www.business-science.io/code-tools/2019/08/15/big-data-dtplyr.html) | Wrangling 4.6M Rows with dtplyr (the NEW data.table backend for dplyr) | Matt Dancho
[2019.08](https://mlr-org.com/docs/mlr3-0-1-0/) | mlr3-0.1.0 | Patrick Schratz
[2019.07](https://www.brodieg.com/2019/07/24/hydra-reformulate/) | Hydra Chronicles, Part IV: Reformulation of Statistics | Brodie Gaslam
[**2019.07**](https://amateurdatasci.rbind.io/post/multiple-columns-data-table/) | Multiple Columns to Multiple Colums at Once | Recle Etino Vibal
[2019.07](https://pavolini.net/2019/07/22/long-to-wide-and-wide-to-long-format-conversion/) | Long to Wide and Wide to Long Format Conversion | Giovanni Pavolini
[2019.07](https://github.com/f0nzie/fread-benchmarks-rsuite/blob/master/README.md) | fread-benchmarks-rsuite | Alfonso R. Reyes
[2019.07](https://tysonbarrett.com//jekyll/update/2019/07/21/BayesianSims/) | Bayesian Power Analysis with `data.table`, `tidyverse`, and `brms` | Tyson Barrett
[**2019.07**](http://rpubs.com/josemz/SDbf) | Making .SD your best friend | José Morales
[**2019.07**](https://pavolini.net/2019/07/19/data-table-s-cube-function/) | data.table's `cube` function | Giovanni Pavolini
[**2019.07**](https://www.infoworld.com/article/3408908/how-to-use-sd-in-the-r-datatable-package.html) | How to use .SD in the data.table package | Sharon Machlis
[2019.07](https://tysonbarrett.com//jekyll/update/2019/07/12/datatable/) | Why I Chose to Learn data.table (and such related things) | Tyson Barrett
[2019.07](https://qz.com/1661872/what-rs-most-popular-tools-say-about-data-science/) | What R’s most popular tools say about the state of data science | Dan Kopf
[2019.07](https://tysonbarrett.com//jekyll/update/2019/07/06/textualanalysis_bible/) | data.table and Text Analysis: Analyzing the Four Gospels | Tyson Barrett
[2019.07](https://pavolini.net/2019/07/09/analizando-datos-con-data-table/)  | Analyzing data with data.table | Giovanni Pavolini
[**2019.07**](https://eliocamp.github.io/codigo-r/en/2019/07/why-i-love-data-table/) | Why I love data.table | Elio Campitelli
[2019.07](https://cdmuir.netlify.app/post/2019-07-09-tidyverse/) | Why I like the Tidyverse | Chris Muir
[2019.07](https://github.com/matloff/TidyverseSkeptic/tree/f7b99a0aea5770b273a3f1d9b6b4dfa500a0a917) | An opinionated view of the Tidyverse "dialect" of the R language, and its promotion by RStudio<br><sub>Circa this revision on GitHub was in effect at the time and widely shared; e.g. [HackerNews](https://news.ycombinator.com/item?id=20362626). Revision announced [2022.04](https://matloff.wordpress.com/2022/04/02/greatly-revised-edition-of-tidyverse-skeptic/).</sub> | Norm Matloff
[**2019.06**](https://atrebas.github.io/post/2019-06-16-learning-japanese/) | Learning Japanese with data.table and ggplot2 | Atrebas
[**2019.06**](https://www.johnmackintosh.com/2019-06-30-datatable-by-a-dummy/) | data.table by a dummy | John MacKintosh
[**2019.06**](http://www.win-vector.com/blog/2019/06/my-favorite-data-table-feature/) | My Favorite data.table Feature | John Mount
[2019.06](https://r-posts.com/coke-vs-pepsi-data-table-vs-tidy-part-2/) | Coke vs. Pepsi? data.table vs. tidy? Part 2) | Beth Milhollin, Russell Zaretzki, and Audris Mockus
[2019.06](https://edwinth.github.io/blog/flamewars/) | The Psychology of Flame Wars | Edwin Thoen
[**2019.06**](http://www.win-vector.com/blog/2019/06/data-table-is-much-better-than-you-have-been-told/) | data.table is Much Better Than You Have Been Told | John Mount
[**2019.06**](http://rpubs.com/mfrasco6/i-love-data-table) | data.table is expressive and powerful | Michael Frasco
[**2019.06**](https://jozef.io/r917-fread-comparisons/) | How data.table's fread can save you a lot of time and memory, and take input from shell commands | Jozef Hajnala
[2019.06](https://www.brodieg.com/2019/06/18/hydra-precision/) | Hydra Chronicles, part III: Catastrophic Imprecision | Brodie Gaslam
[2019.06](https://www.brodieg.com/2019/06/10/base-vs-data-table/) | Hydra Chronicles, part II: beating data.table at its own game | Brodie Gaslam
[2019.06](https://towardsdatascience.com/an-overview-of-pythons-datatable-package-5d3a97394ee9) | An Overview of Python's Datatable package | Parul Pandey
[**2019.06**](https://unconj.ca/blog/for-and-against-data-table.html) | For and Against data.table | Aaron Jacobs
[**2019.05**](https://twitter.com/MeganStodel/status/1134014383615565826) | Three reasons why I use data.table | Megan Stodel
[2019.05](http://www.win-vector.com/blog/2019/05/timing-working-with-a-row-or-a-column-from-a-data-frame/) | Timing Working With a Row or a Column from a data.frame | John Mount
[2019.05](https://datascienceplus.com/using-data-cubes-with-r/) | Using Data Cubes with R | Kristian Larsen
[2019.05](https://blog.r-hub.io/2019/05/02/cranlogs-2-1-1/) | cranlogs 2.1.1 is on CRAN! | R-hub blog
[2019.05](https://tdhock.github.io/blog/2019/windows-dll/) | R package installation on windows considered harmful | Toby Dylan Hocking
[2019.05](https://www.brodieg.com/2019/05/17/pixie-dust/) | Hydra Chronicles, part I: Pixie Dust | Brodie Gaslam
[**2019.04**](https://martinctc.github.io/blog/using-data.table-with-magrittr-pipes-best-of-both-worlds/) | Using data.table with magrittr pipes: best of both worlds | Martin Chan
[2019.04](http://www.win-vector.com/blog/2019/04/what-are-the-popular-r-packages/) | What are the Popular R Packages? | John Mount
[2019.04](https://r-posts.com/coke-vs-pepsi-data-table-vs-tidy-examining-consumption-preferences-for-data-scientists/) | Coke vs. Pepsi? data.table vs. tidy? Examining Consumption Preferences for Data Scientists | Audris Mockus
[**2019.03**](https://atrebas.github.io/post/2019-03-03-datatable-dplyr/) | A data.table and dplyr tour | Atrebas
[2019.03](http://dirk.eddelbuettel.com/blog/2019/03/14/#020_dependency_badges) | Dependencies. Now with badges! | Dirk Eddelbuettel
[2019.03](http://www.win-vector.com/blog/2019/03/unit-tests-in-r/) | Unit Tests in R | John Mount
[**2019.03**](https://jozefhajnala.gitlab.io/r/r912-datatable-grouping-sets/) | Creating blazing fast pivot tables from R with data.table - now with subtotals using grouping sets | Jozef Hajnala
[2019.02](https://www.brodieg.com/2019/02/24/a-strategy-for-faster-group-statisitics/) | A strategy for faster group statistics | Brodie Gaslam
[2019.02](https://jozefhajnala.gitlab.io/r/r911-datatable-cedta/) | Verbose data.table and uncovering hidden cedta's data table awareness decisions | Jozef Hajnala
[2018.12](http://www.win-vector.com/blog/2018/12/timing-grouped-means/) | Timing Grouped Mean Calculation in R | John Mount
[2018.12](https://jozefhajnala.gitlab.io/r/r008-sorting-data/) | How to sort data by one or more columns with base R, dplyr and data.table | Jozef Hajnala
[2018.12](https://r-some-blog.blogspot.com/2018/12/smartly-select-and-mutate-data-frame_9.html) | Smartly select and mutate data frame columns, using dict | Roman Pahl
[2018.11](http://www.deeplytrivial.com/2018/11/statistics-sunday-reading-and-creating.html) | Statistics Sunday: Reading and Creating a Data Frame with Multiple Text Files | Sara Locatelli
[2018.11](https://amateurdatasci.rbind.io/post/wrangling-manipulation-ph-cpi-data-table/) | Wrangling and Manipulation of Monthly Philippine Consumer Price Index | Recle Vibal
[2018.10](https://www.r-bloggers.com/now-fread-from-data-table-can-read-gz-and-bz2-files-directly/) | Now "fread" from data.table can read "gz" and "bz2" files directly | Pradeep Mavuluri
[2018.10](https://jozefhajnala.gitlab.io/r/r006-merge/) | How to perform merges (joins) on two or more data frames with base R, tidyverse and data.table | Jozef Hajnala
[2018.10](https://jozefhajnala.gitlab.io/r/r005-import-csvs/) | How to import a directory of csvs at once with base R and data.table. Can you guess which way is the fastest? | Jozef Hajnala
[2018.10](http://www.win-vector.com/blog/2018/10/some-r-guides-tidyverse-and-data-table-versions/) | Some R Guides: tidyverse and data.table Versions | John Mount
[2018.10](http://www.win-vector.com/blog/2018/10/running-the-same-task-in-python-and-r/) | Running the Same Task in Python and R | John Mount
[2018.10](https://recology.info/2018/10/limiting-dependencies/) | Limiting dependencies in R package development | Scott Chamberlain
[**2018.09**](http://www.win-vector.com/blog/2018/09/r-tip-give-data-table-a-try/) | R Tip: Give data.table a try | John Mount
[2018.08](http://www.win-vector.com/blog/2018/08/timings-of-a-grouped-rank-filter-task/) | Timings of a Grouped Rank Filter Task | John Mount
[2018.08](http://www.win-vector.com/blog/2018/08/r-tip-use-radix-sort/) | R Tip: Consider Radix Sort | John Mount
[2018.08](http://www.win-vector.com/blog/2018/08/meta-packages-nails-in-crans-coffin/) | Meta-packages, nails in CRAN’s coffin | John Mount
[2018.07](https://www.mango-solutions.com/blog/earl-london-interviews-patrik-punco-noz-medien) | EARL London interviews – Patrik Punco, NOZ Medien | Mango Solutions
[2018.07](http://www.win-vector.com/blog/2018/07/speed-up-your-r-work/) | Speed up your R Work | John Mount
[2018.06](https://www.linkedin.com/pulse/python-data-analysis-really-simple-ferenc-bodon-ph-d-) | Python for data analysis… is it really simple?!? | Ferenc Bodon
[2018.06](https://intellixus.com/2018/06/29/r-and-data-when-should-we-use-relational-databases/) | R and Data – When Should we Use Relational Databases? | Claude Seidman
[2018.06](https://www.rdatagen.net/post/re-referencing-to-estimate-effects-when-there-is-interaction/) | Re-referencing factor levels to estimate standard errors when there is interaction turns out to be a really simple solution | Keith Goldfeld
[2018.06](https://stevenmortimer.com/most-starred-r-packages-on-github/) | Most Starred R Packages on GitHub | Steven Mortimer
[2018.06](https://www.r-exercises.com/2018/06/22/melt-and-cast-the-shape-of-your-data-frame-exercises/) | Melt and Cast The Shape of Your Data-Frame: Exercises | sindri
[**2018.06**](https://www.r-exercises.com/2018/06/08/sharpening-the-knives-in-the-data-table-toolbox-exercises/) | Sharpening The Knives in The data.table Toolbox: [[Exercises](https://www.r-exercises.com/2018/06/08/sharpening-the-knives-in-the-data-table-toolbox-exercises/)] [[Solutions](https://www.r-exercises.com/2018/06/08/sharpening-the-knives-in-the-data-table-toolbox-solutions/)] | sindri
[**2018.06**](http://www.win-vector.com/blog/2018/06/rqdatatable-rquery-powered-by-data-table/) | rqdatatable: rquery Powered by data.table | John Mount
[2018.04](https://www.daeconomist.com/post/2018-04-08-an-r-vlookup-not-so-silly-idea/) | An R vlookup? Not so silly idea | Hanjo Oden
[2018.04](https://opremicsolutions.de/index.php/benchmarking-the-six-most-used-manipulations-for-data-tables-in-r/#Blog) | Benchmarking the six most used manipulations for data.tables in R | Opremic
[2018.04](https://medium.com/convoy-tech/down-the-auc-rabbit-hole-and-into-open-source-part-2-6bae2fd26ebc) | Down the AUC Rabbit Hole and into Open Source: Part 2 | Michael Frasco
[2018.04](https://medium.com/convoy-tech/down-the-auc-rabbit-hole-and-into-open-source-part-1-42c47e90e357) | Down the AUC Rabbit Hole and into Open Source: Part 1 | Michael Frasco
[2018.04](https://franknarf1.github.io/r-tutorial/_book/tables.html) | Quick R Tutorial | Frank Erickson
[2018.03](https://www.statworx.com/de/blog/pandas-vs-data-table-a-study-of-data-frames-part-2/) | pandas vs. data.table – A study of data-frames – Part 2 | Tobias Krabel
[2018.02](https://www.thoughtworks.com/insights/blog/retail-analytics-hours-seconds-using-r) | Retail analytics: from hours to seconds using R | Bharani Subramaniam
[2018.02](https://www.statworx.com/de/blog/pandas-vs-data-table-a-study-of-data-frames/) | pandas vs. data.table – A study of data-frames | Christian Moreau
[2018.02](https://www.codementor.io/zhuojiadai/julia-vs-r-vs-python-string-sort-performance-an-unfinished-journey-to-optimizing-julia-s-performance-f57tf9f8s) | Julia vs R vs Python: string-sort performance + an unfinished journey to optimizing Julia's performance | ZJ
[2018.02](https://scottishsnow.wordpress.com/2018/02/18/dplyr-lapply-for-loop/) | dplyr, (mc)lapply, for-loop and speed | Mike Spencer
[2018.02](https://lbusettspatialr.blogspot.it/2018/02/speeding-up-spatial-analyses-by.html) | Speeding up spatial analyses by integrating `sf` and `data.table`: a test case | Lorenzo Busetto
[2018.02](https://mathewanalytics.com/2018/02/18/packages-for-getting-started-with-time-series-analysis-in-r/) | Packages for Getting Started with Time Series Analysis in R | Abraham Mathew
[2018.02](http://blog.revolutionanalytics.com/2018/02/dataexplorer.html) | DataExplorer: Fast Data Exploration With Minimum Code | Boxuan Cui
[2018.01](http://www.win-vector.com/blog/2018/01/supercharge-your-r-code-with-wrapr/) | Supercharge your R code with wrapr | John Mount
[2018.01](https://www.enchufa2.es/archives/tidyverse-and-data-table-sitting-side-by-side-and-then-base-r-walks-in.html) | Tidyverse and data.table, sitting side by side… and then base R walks in | Iñaki Úcar
[2018.01](http://dirk.eddelbuettel.com/blog/2018/01/21/#015_tidyverse_and_datatable_part_1) | Tidyverse and data.table, sitting side by side (Part 1) | Dirk Eddelbuettel
[2018.01](http://www.win-vector.com/blog/2018/01/base-r-can-be-fast/#comment-66744) | Base R can be Fast | John Mount
[2018.01](http://blog.fstpackage.org/2018/01/fst_0.8.0/) | Lightning fast serialization of datasets using the fst package | Mark Klik
[2018.01](http://www.win-vector.com/blog/2018/01/rquery-fast-data-manipulation-in-r/) | rquery: Fast Data Manipulation in R | John Mount
[**2017.12**](http://blog.revolutionanalytics.com/2017/12/data-table-video.html) | A tour of the data.table package by creator Matt Dowle | David Smith
[2017.12](http://www.win-vector.com/blog/2017/12/more-pipes-in-r/) | More Pipes in R | John Mount
[2017.12](https://mlr-org.github.io/Team-Rtus-wins-MunichRe-Datathon/) | Team Rtus wins Munich Re Datathon with mlr | Jann Goschenhofer
[2017.12](https://magesblog.com/post/correlated-lognormal-chain-ladder-model/) | Correlated log-normal chain-ladder model | Markus Gesmann
[2017.11](https://channel9.msdn.com/Events/useR-international-R-User-conferences/useR-International-R-User-2017-Conference/How-we-built-a-Shiny-App-for-700-users) | How we built a Shiny App for 700 users | Olga Mierzwa-Sulima
[2017.11](https://www.codementor.io/@evalparse/an-empirical-study-of-group-by-strategies-in-julia-dagnosell) | An empirical study of group-by strategies in Julia | ZJ
[**2017.11**](http://r-spatial.org/r/2017/11/13/perp-performance.html) | Using data.table and Rcpp to scale geo-spatial analysis with sf | Tim Appelhans
[2017.11](http://gallery.rcpp.org/articles/creating-integer64-and-nanotime-vectors/) | Creating integer64 and nanotime vectors in C++ | Dirk Eddelbuettel
[2017.10](https://stackoverflow.blog/2017/10/10/impressive-growth-r/) | The Impressive Growth of R | David Robinson
[**2017.10**](https://mathewanalytics.com/2017/09/30/data-table-by-example-part-3/) | Data.Table by Example – Part 3 | atmathew
[2017.09](https://www.codementor.io/zhuojiadai/speed-of-data-manipulation-in-julia-vs-r-cd7praapv) | Speed of data manipulations in Julia vs R | ZJ
[**2017.09**](https://mathewanalytics.com/2017/09/27/data-table-by-example-part-2/) | Data.Table by Example – Part 2 | atmathew
[**2017.09**](https://mathewanalytics.com/2017/09/26/data-table-by-example-part-1/) | Data.Table by Example – Part 1 | atmathew
[**2017.09**](https://www.r-bloggers.com/beyond-the-basics-of-data-table-smooth-data-exploration/) | Beyond the basics of data.table: Smooth data exploration | Sindri
[2017.09](http://r-statistics.co/Strategies-To-Improve-And-Speedup-R-Code.html) | Strategies to Speed-up R Code | Selva Prabhakaran
[**2017.08**](https://billyfung.com/writing/2017/08/r-dplyr-vs-data-table/) | Is the Hadleyverse the only option? | Billy Fung
[**2017.08**](http://www.r-exercises.com/2017/08/23/basics-of-data-table-smooth-data-exploration/) | Basics of data.table: Smooth data exploration | Sindri
[**2017.08**](https://sahirbhatnagar.com/blog/2017/08/11/polygenic-risks-scores-with-data.table-in-r/) | Polygenic Risks Scores with data.table in R | Sahir Rai Bhatnagar
[2017.08](http://johnmackintosh.com/2017-07-27-July_Roundup/) | July(ish) Update | John MacKintosh
[2017.08](http://dirk.eddelbuettel.com/blog/2017/08/03/#r_for_system_administration) | R for System Adminstration | Dirk Eddelbuettel
[**2017.07**](https://www.gl-li.com/2017/07/25/compare-data.table-pipes-and-magrittr-pipes/) | Compare data.table pipes and magrittr pipes | Guanglai Li
[**2017.06**](https://www.listendata.com/2016/10/r-data-table.html) | data.table tutorial (with 50 examples) | Deepanshu Bhalla
[**2017.06**](https://www.datacamp.com/community/tutorials/data-table-cheat-sheet) | The data.table R Package Cheat Sheet | Karlijn Willems
[**2017.06**](http://www.r-exercises.com/2017/06/29/data-manipulation-with-data-table-part-2/) | Data Manipulation with data.table (part 2) | Biswarup Ghosh
[2017.06](http://multithreaded.stitchfix.com/blog/2017/06/15/beware-r-in-production/) | R in pRoduction: theRe be dRagons! | Tim Sweetser and Kyle Schmaus
[2017.06](https://blog.dominodatalab.com/zillow-kaggle/) | Improving Zillow’s Zestimate with 36 Lines of Code |  Eduardo Ariño de la Rubia
[**2017.06**](http://www.r-exercises.com/2017/06/15/data-manipulation-with-data-table-part-1/) | Data Manipulation with data.table (part 1) | Biswarup Ghosh
[2017.05](https://moderndata.plot.ly/plotly-4-7-0-now-on-cran/) | plotly 4.7.0 now on CRAN | Carson Sievert
[2017.05](https://rud.is/b/2017/05/23/r%E2%81%B6-idiomatic-for-the-people/) | R⁶ — Idiomatic (for the People) | Bob Rudis
[2017.05](http://kbroman.org/blog/2017/05/11/reading/writing-biggish-data-revisited/) | Reading/writing biggish data, revisited | Karl Broman
[2017.05](http://www.win-vector.com/blog/2017/05/dplyr-in-context/#comment-66533) | dplyr in context | John Mount
[2017.05](http://r-posts.com/everyone-knows-that-loops-in-r-are-to-be-avoided-but-vectorization-is-not-always-possible/) | Everyone knows that loops in R are to be avoided but vectorization is not always possible | Keith Goldfeld
[2017.04](http://padamson.github.io/r/ggplot2/dplyr/fread/2017/04/22/rwml-R-chapter-6-nyc-taxi-eda.html) | R code to accompany Real-World Machine Learning (Chapter 6): Exploring NYC Taxi Data | Paul Adamson
[2017.04](http://blog.appsilondatascience.com/rstats/2017/04/11/fast-data-load.html) | Fast data loading from files to R | Olga Mierzwa-Sulima
[2017.03](https://www.linkedin.com/pulse/data-manipulation-python-pandas-r-datatable-fisseha-berhane-phd/) | Data Manipulation with Python Pandas and R Data.Table | Fisseha Berhane
[2017.03](http://blog.appsilondatascience.com/rstats/2017/03/02/r-fast-lookup.html) | Fast data lookups in R: dplyr vs data.table | Marek Rogala
[2017.02](http://dsnotes.com/post/2017-02-07-large-data-feature-hashing-and-online-learning-part-2/) | Fitting logistic regression on 100gb dataset on a laptop | Dmitriy Selivanov
[2017.02](http://dsnotes.com/post/2017-01-27-lessons-learned-from-outbrain-click-prediction-kaggle-competition/) | Large data, feature hashing and online learning | Dmitriy Selivanov
[2017.02](http://ellisp.github.io/blog/2017/02/18/svmlite) | Moving largish data from R to H2O - spam detection with Enron emails | Peter Ellis
[2017.01](https://cran.r-project.org/web/packages/xgboost/vignettes/discoverYourData.html) | Discover your data (XGBoost vignette) | Tianqi Chen, Tong He, Michaël Benesty, Yuan Tang
[2017.01](https://www.r-bloggers.com/fst-fast-serialization-of-r-data-frames/) | fst: Fast serialization of R data frames | David Smith
[2017.01](http://www.fstpackage.org/) | fst: Lightning Fast Serialization of Data Frames | Mark Klik
[2017.01](http://johnmackintosh.com/2017-01-15-taming-wild-spreadsheets/) | R to the Rescue | John Mackintosh
[2016.12](http://blog.revolutionanalytics.com/2016/12/food-inspection-forecasting.html) | Using R to prevent food poisoning in Chicago | David Smith
[2016.12](http://blog.h2o.ai/2016/12/behind-the-scenes-of-cran) | Behind the scenes of CRAN | Matt Dowle
[2016.12](http://dirk.eddelbuettel.com/blog/2016/12/16/#nanotime_0.0.1) | nanotime 0.0.1: New package for Nanosecond Resolution Time for R | Dirk Eddelbuettel
[2016.12](http://www.win-vector.com/blog/2016/12/does-replyrlet-work-with-data-table/) | Does replyr::let work with data.table? | John Mount
[**2016.12**](https://github.com/ruddjm/data.table/blob/master/dataDotTable.ipynb) | data.table: Where Have You Been All My Life? | JoAnn Rudd Alvarez
[2016.12](http://www.win-vector.com/blog/2016/12/organize-your-data-manipulation-in-terms-of-grouped-ordered-apply/#comment-66404) | Organize your data manipulation in terms of “grouped ordered apply” | John Mount
[**2016.12**](https://rveryday.wordpress.com/2016/12/02/comparing-a-mysql-query-with-a-data-table-in-r/) | Comparing a MySQL Query with a Data Table in R | Douglas Rice
[2016.11](https://habrahabr.ru/company/microsoft/blog/316032/) | data.table: squeeze the maximum speed when using data in R | Stanislav Chistyakov
[2016.10](http://rpubs.com/Vincent/DataWrangling) | Data Wrangling: Quick Guide for dplyr, data.table and R build-in data.frame | Vincent Cao
[2016.09](https://www.analyticsvidhya.com/blog/2016/09/this-machine-learning-project-on-imbalanced-data-can-add-value-to-your-resume) | This Machine Learning Project on Imbalanced Data Can Add Value to Your Resume | Manish Saraswat
[**2016.09**](http://www.itsakettle.com/rolling) | Rolling a join | Will Rogers
[2016.07](https://ttvand.github.io/Winning-approach-of-the-Facebook-V-Kaggle-competition/) | Winning approach of the Facebook V Kaggle competition | Tom Van de Wiele
[2016.07](https://matloff.wordpress.com/2016/07/17/new-release-of-partools-package/) | New release of partools package | Norm Matloff
[2016.07](https://matloff.wordpress.com/2016/07/07/bad-coder-bad-coder/) | Bad Coder, Bad Coder! | Norm Matloff
[**2016.06**](https://rollingyours.wordpress.com/2016/06/14/fast-aggregation-of-large-data-with-the-data-table-package/) | Intro to the data.table package | Steve Pittard
[**2016.06**](https://www.toptal.com/r/boost-your-data-munging-with-r) | Boost Your Data Munging with R | Jan Gorecki
[2016.06](http://rpubs.com/jalapic/sbs) | Improving Season on Season | James P. Curley
[**2016.06**](http://r-norberg.blogspot.fr/2016/06/understanding-datatable-rolling-joins.html) | Understanding data.table Rolling Joins | Robert Norberg
[2016.05](http://jcarroll.com.au/2016/05/30/seed/) | From a (set.)seed grows a mighty dataset | Jonathan Carroll
[2016.05](http://blog.revolutionanalytics.com/2016/05/feather-package.html) | Feather: fast, interoperable data import/export for R | David Smith
[2016.05](http://datascienceplus.com/best-packages-for-data-manipulation-in-r/) | Best packages for data manipulation in R | Fisseha Berhane
[2016.05](http://datascience-enthusiast.com/R/favorite_data_manupilation_packages.html) | My Two favorite Packages for Data Manipulation in R | Fisseha Berhane
[**2016.05**](http://www.analyticsvidhya.com/blog/2016/05/h2o-data-table-build-models-large-data-sets) | Use H2O and data.table to build models on large data sets in R | Manish Saraswat
[2016.05](http://blog.dominodatalab.com/the-r-data-i-o-shootout/) | The R Data I/O Shootout | Eduardo Ariño de la Rubia
[2016.05](http://blog.h2o.ai/2016/05/red-herring-bites/) | Red herring bites | Matt Dowle
[**2016.05**](http://www.analyticsvidhya.com/blog/2016/05/data-table-data-frame-work-large-data-sets/) | data.table() vs data.frame() – Learn to work on large data sets in R | Manish Saraswat
[2016.04](http://wesmckinney.com/blog/feather-its-the-metadata/) | Feather: it's about metadata | Wes McKinney
[**2016.04**](http://blog.h2o.ai/2016/04/fast-csv-writing-for-r/) | Fast csv writing for R | Matt Dowle
[2016.04](http://md.ekstrandom.net/blog/2016/04/using-r/) | I'll Keep Using R | Michael Ekstrand
[**2016.04**](http://www.win-vector.com/blog/2016/04/data-table-objects-should-not-be-considered-data-frame-instances-in-r/) | data.table objects should not be considered data.frame instances in R [retracted] | John Mount
[2016.04](http://www.datasciencecentral.com/profiles/blogs/learning-r-in-seven-simple-steps) | Learning R in Seven Simple Steps |  Martijn Theuwissen
[**2016.04**](http://itsalocke.com/r-quick-tip-collapse-a-lists-of-data-frames-with-data-table/) | Collapsing lists of data.frames with data.table | Steph Locke
[2016.04](http://datascienceplus.com/working-with-databases-in-r/) | Working with databases in R | Fisseha Berhane
[**2016.03**](http://r-exercises.com/2016/03/21/data-table-exercises-keys-and-subsetting/) | Data table exercises: keys and subsetting | Han de Vries
[2016.03](http://datascienceplus.com/performing-sql-selects-on-r-data-frames/) | Performing SQL selects on R data frames | Fisseha Berhane
[2016.02](http://dsnotes.com/articles/r-read-hdfs) | Read from hdfs with R. Brief overview of SparkR | Dmitriy Selivanov
[2016.02](http://www.pbs.org/newshour/bb/chicago-revamps-restaurant-inspections-by-tapping-into-social-media/) | Up to code? An algorithm is helping Chicago health officials predict restaurant safety violations (featured on TV at [06:40](http://www.pbs.org/newshour/bb/chicago-revamps-restaurant-inspections-by-tapping-into-social-media/)). [[Tweet](https://twitter.com/Geneorama/status/699284871211048960)] [[Code](https://github.com/Chicago/food-inspections-evaluation)] | PBS NewsHour
[2016.01](http://datascienceplus.com/strategies-to-speedup-r-code/) | Strategies to Speedup R Code | Selva Prabhakaran
[2015.12](http://opiateforthemass.es/articles/R-packages-in-2015/) | Our R package roundup 2015 | Christoph Safferling
[2015.12](http://robjhyndman.com/hyndsight/fpp-downloads/#comment-2479833620) | Who’s downloading the forecast package? | Rob J Hyndman
[**2015.12**](http://jangorecki.github.io/blog/2015-12-11/Solve-common-R-problems-efficiently-with-data.table.html) | Solve common R problems efficiently with data.table | Jan Gorecki
[**2015.11**](http://datascienceplus.com/efficient-aggregation-using-data-table/) | Efficient aggregation (and more) using data.table | David Kun
[**2015.11**](http://jangorecki.github.io/blog/2015-11-23/data.table-index.html) | Scaling data.table with index | Jan Gorecki
[2015.11](http://www.kdnuggets.com/2015/11/h2o-world-highlights-day2.html) | H2O World 2015 – Day 2 Highlights | Anmol Rajpurohit, KDnuggets
[2015.11](http://blog.revolutionanalytics.com/2015/11/h2o-world-2015.html) | H2O World 2015 | Joseph Rickert
[2015.11](talks/PressReport_451Research_201511.pdf) | H2O.ai raises $20m series B to capitalize on rapid open source machine-learning growth | Matt Aslett, 451 Research
[2015.10](http://datascience.la/r-and-impala-its-better-to-kiss-than-using-java/) | R and Impala: it's better to KISS than using Java | Gergely Daroczi
[**2015.10**](http://www.markhneedham.com/blog/2015/10/02/r-data-table-finding-the-maximum-row/) | R: data.table – Finding the maximum row | Mark Needham
[2015.09](http://www.markhneedham.com/blog/2015/09/25/r-querying-a-20-million-line-csv-file-data-table-vs-data-frame/) | Querying a 20 million line CSV file – data.table vs data frame | Mark Needham
[**2015.09**](https://rpubs.com/carbonmetrics/datatable_ihub) | Data ergonomics with data.table, iHub Nairobi, with [supporting materials](http://rpubs.com/carbonmetrics/datatable) | Henk Harmsen
[2015.09](https://www.youtube.com/watch?v=F-7in6Lzdqw) | R Stories from the Trenches [[Video](https://www.youtube.com/watch?v=F-7in6Lzdqw)] [[Slides](https://speakerdeck.com/szilard/r-stories-from-the-trenches-budapest-r-meetup-aug-2015?slide=59)] | Szilard Pafka
[**2015.09**](http://brooksandrew.github.io/simpleblog/articles/advanced-data-table/) | Advanced Tips and Tricks with data.table | Andrew Brooks
[2015.08](https://github.com/stephlocke/Rtraining/blob/master/inst/handouts/fundamentals/tablewrangling.Rmd) | data.table cookbook | Steph Locke
[**2015.07**](http://zevross.com/blog/2015/07/09/overlap-joins-in-r-a-speed-comparison-with-packages-sqldf-and-data-table-3/) | Overlap joins in R: a speed comparison with packages sqldf and data.table | Zev Ross
[2015.06](https://jangorecki.github.io/blog/2015-06-30/Data-Warehousing-with-R.html) | Data Warehousing with R | Jan Gorecki
[**2015.06**](http://jangorecki.github.io/blog/2015-06-03/dtq.html) | Auditing data transformation | Jan Gorecki
[2015.06](http://www.magesblog.com/2015/06/back-from-rfinance-in-chicago.html) | Back from R/Finance in Chicago | Markus Gesmann
[2015.05](http://www.slideshare.net/AlexMerle/data-munging-r) | Fast data munging in R | Alexander Konduforov
[2015.05](http://jeffreyhorner.tumblr.com/post/120109449643/no-this-is-how-you-dplyr-and-data-table) | No THIS Is How You dplyr and data.table! | Jeffrey Horner
[2015.05](http://blog.revolutionanalytics.com/2015/05/random-walks-and-datatable.html) | Comparing data frames, data.table and dplyr with random walks | David Smith
[2015.05](http://freakonometrics.hypotheses.org/19645) | Working with "large" datasets, with dplyr and data.table | Arthur Charpentier
[**2015.04**](http://zvfak.blogspot.de/2015/04/comparing-execution-time-between.html#comment-form) | Comparing the execution time between foverlaps and findOverlaps [data.table vs GenomicRanges] | Katarzyna Wręczycka
[2015.04](http://www.information-management.com/blogs/Open-Source-Business-Intelligence-Evolution-Options-R-10026845-1.html) | Open Source Business Intelligence: Then and Now | Steve Miller
[2015.04](https://procomun.wordpress.com/2015/04/14/mapping-flows-in-r-with-data-table-and-lattice/) | Mapping Flows in R with data.table and lattice | Oscar Perpiñán Lamigueiro
[**2015.03**](http://www.openanalytics.eu/blog/need-processing-speed-datatable) | Need for Processing Speed: data.table | OpenAnalytics
[2015.03](https://www.r-bloggers.com/getting-data-from-an-online-source/) | Getting Data From An Online Source |  Robert Norberg
[**2015.02**](http://blog.datacamp.com/data-table-r-tutorial/) | A data.table R tutorial by DataCamp: intro to DT[i, j, by] | DataCamp
[**2015.02**](http://www.magesblog.com/2015/02/minimal-examples-help.html) | Minimal example for joining data.tables | Markus Gesmann
[2015.01](http://www.gettinggeneticsdone.com/2015/01/microbenchmark-package-r-compare-runtime-r-expressions.html) | Using the microbenchmark package to compare the execution time of R expressions | Stephen Turner
[2015.01](http://randyzwitch.com/sessionizing-log-data-using-data-table-follow-2/) | Sessionizing Log Data Using data.table | Randy Zwitch
[2015.01](http://www.r-bloggers.com/r-in-business-intelligence/) | R in Business Intelligence | Jan Gorecki
[2014.12](http://datascience.la/dplyr-and-a-very-basic-benchmark/) | dplyr and a very basic benchmark | Szilard Pafka
[**2014.12**](https://rstudio-pubs-static.s3.amazonaws.com/52230_5ae0d25125b544caab32f75f0360e775.html) | JOINing data in R using data.table | Ronald Stalder
[2014.12](http://www.information-management.com/blogs/Tips-Data-Science-10026374-1.html) | Cheat Sheets for Data Science | Steve Miller
[2014.11](http://blog.revolutionanalytics.com/2014/11/partying-r-style.html) | Partying R Style with Sqor Sports, R on Azure, and data.table | Joseph Rickert
[**2014.11**](http://blog.datacamp.com/data-table-cheat-sheet/) | The data.table Cheat Sheet | DataCamp
[2014.11](http://blog.revolutionanalytics.com/2014/11/some-highlights-of-h20-world.html) | Some R Highlights from H20 World | Joseph Rickert
[**2014.10**](http://blog.datacamp.com/data-analysis-the-data-table-way-introducing-datacamps-newest-course/) | Complete data.table tutorial: data analysis the data.table way | DataCamp
[**2014.10**](http://www.information-management.com/blogs/data-table-university-10026160-1.html) | data.table University | Steve Miller
[2014.10](http://www.magesblog.com/2014/10/visualising-seasonality-of-atlantic.html) | Visualising the seasonality of Atlantic windstorms | Markus Gesmann
[2014.08](http://radar.oreilly.com/2014/08/scaling-up-data-frames.html) | Scaling up data frames | Ben Lorica
[**2014.08**](http://www.wisdomandwonder.com/link/9024/data-table-for-r) | data.table for R | Grant Rettke
[2014.08](http://www.joyofdata.de/blog/mongodb-state-of-the-r-rmongodb/) | MongoDB – State of the R | Raffael Vogler
[**2014.08**](http://datascience.la/matt-dowles-data-table-talk-from-user-2014/) | **VIDEO** Matt Dowle's data.table talk from useR! 2014 | Eduardo Ariño de la Rubia
[2014.08](http://blog.r-enthusiasts.com/2014/08/22/pro-grammar-and-devel-hoper/) | Pro Grammar and Devel Hoper | Romain Francois
[**2014.08**](http://starkingdom.co.uk/2014/08/15/faster-csv-import-with-r/) | Faster CSV Import with R | Phill Clarke
[2014.07](http://www.slideshare.net/DataRobot/final-10-r-xc-36610234) | 10 R Packages to Win Kaggle Competitions | Xavier Conort
[**2014.07**](http://gormanalysis.com/r-data-table-rolling-joins/) | R – Data.Table Rolling Joins | Ben Gorman
[2014.07](http://blog.revolutionanalytics.com/2014/07/dependencies-of-popular-r-packages.html) | Dependencies of popular R packages | Andrie de Vries
[2014.07](http://kbroman.wordpress.com/2014/07/02/2014-user-conference-days-1-2/) | 2014 useR! conference, days 1-2 | Karl Broman
[**2014.06**](http://lamages.blogspot.com/2014/06/the-joy-of-joining-datatables.html) | The joy of joining data.tables | Markus Gesmann
[2014.06](http://www.exegetic.biz/blog/2014/06/concatenating-a-list-of-data-frames/?utm_source=rss&utm_medium=rss&utm_campaign=concatenating-a-list-of-data-frames) | Concatenating a list of data frames | Andrew
[2014.05](http://www.information-management.com/blogs/r-finance-2014-10025690-1.html) | R/Finance 2014 | Steve Miller
[**2014.05**](http://www.marketingdistillery.com/2014/05/05/working-with-large-data-sets-in-r-the-data-table-module/) | Working with large data sets in R - data.table and dcast | Kamil Bartocha
[2014.05](http://fabiomarroni.wordpress.com/2014/05/02/reading-larga-data-tables-in-r/) | Reading large data tables in R | Fabio Marroni
[2014.04](http://vikparuchuri.com/blog/exploring-us-healthcare-data/) | Exploring US healthcare data | Vik Paruchuri
[**2014.04**](http://www.brodieg.com/?p=7) | data.table vs dplyr in split apply combine style analysis | Brodie G
[2014.02](http://www.information-management.com/blogs/dueling-r-and-python-followup-10025293-1.html) | Dueling R and Python Followup | Steve Miller
[2014.02](http://statcompute.wordpress.com/2014/02/11/efficiency-of-importing-large-csv-files-in-r/) | Efficiency of Importing Large CSV Files in R | statcompute
[**2014.01**](http://arunsrinivasan.github.io/dplyr_benchmark/) | Benchmark on baseball data: dplyr (0.1) and data.table (1.8.10) [[tweet](https://twitter.com/arun_sriniv/status/426081435565322240)] | Arun Srinivasan and Matt Dowle
[2014.01](http://blog.datascienceretreat.com/post/69789735503/r-the-good-parts) | R: the good parts | Jose Quesada
[**2014.01**](http://educate-r.org//2014/01/06/FavDataTable/) | Two of my favorite data.table features | Brandon Le Beau
[**2014.01**](http://educate-r.org//2014/01/24/usePlyr/) | When I use plyr/dplyr/data.table | Educate-R
[2013.12](http://lamages.blogspot.com/2013/12/review-kolner-r-meeting-13-december-2013.html) | Review: Kölner R Meeting 13 December 2013 | Markus Gesmann
[**2013.09**](http://www.r-statistics.com/2013/09/a-speed-test-comparison-of-plyr-data-table-and-dplyr/) | A speed comparison of plyr, data.table and dplyr | Jake Russ
[2013.08](http://news.mrdwab.com/2013/08/28/an-r-function-like-order-from-stata/) | An R function like “order” from Stata | Ananda Mahto
[2013.07](https://theodi.org/blog/fig-data-11-tips-how-handle-big-data-r-and-1-bad-pun) | Fig Data: 11 Tips on How to Handle Big Data in R (and 1 Bad Pun) | Ulrich Atz
[2013.07](http://www.information-management.com/blogs/a-bottom-up-start-on-big-data-analytics-10024602-1.html) | A Bottom-up Start on Big Data Analytics | Steve Miller
[2013.06](http://allthingsr.blogspot.co.uk/2013/06/simulating-map-reduce-in-r-for-big-data.html) | Simulating Map-Reduce in R for Big Data Analysis Using Flights Data | Jitender Aswani
[2013.06](http://statcompute.wordpress.com/2013/06/09/improve-the-efficiency-in-joining-data-with-index/) |  Improve The Efficiency in Joining Data with Index | statcompute
[2013.04](http://www.noamross.net/blog/2013/4/25/faster-talk.html) | FasteR! HigheR! StrongeR! – A Guide to Speeding Up R Code for Busy People | Noam Ross
[**2013.04**](http://procomun.wordpress.com/2013/04/22/using-data-table-for-binning/) | Using data.table for binning | Oscar Perpiñán Lamigueiro
[**2013.03**](http://xrgb.blogspot.co.uk/2013/03/rmark-datatable-merge-vs-core-merge.html) | RMark: data.table merge vs core merge | Xachriel
[**2013.02**](http://www.dataparadigms.com/posts/2013/02/data-dot-frame-or-data-dot-table/) | data.table or data.frame? | DataParadigms
[2013.01](http://statcompute.wordpress.com/2013/01/29/another-benchmark-for-joining-two-data-frames/) | Another Benchmark for Joining Two Data Frames | statcompute
[2013.01](http://statcompute.wordpress.com/2013/01/01/efficiecy-of-extracting-rows-from-a-data-frame-in-r/) | Efficiecy of Extracting Rows from A Data Frame in R | statcompute
[2013.01](http://statcompute.wordpress.com/2013/01/29/efficiency-in-joining-two-data-frames/) | Efficiency in Joining Two Data Frames | statcompute
[**2012.12**](http://statcompute.wordpress.com/2012/12/29/surprising-performance-of-data-table-in-data-aggregation/) | Surprising Performance of data.table in Data Aggregation | Wensui Liu
[**2012.11**](http://lamages.blogspot.com/2012/11/datatable-rocks-data-manipulation-fast.html) | Data.table rocks! Data manipulation the fast way in R | Markus Gesmann
[**2012.10**](http://freigeist.devmag.net/r/650-r-function-generate-a-panel-data-table-or-data-frame-to-fill-with-data.html) | Generate a panel data.table or data.frame to fill with data | Thiemo Fetzer
[**2012.06**](http://lamages.blogspot.com/2012/06/transforming-subsets-of-data-in-r-with.html) | Transforming subsets of data in R with by, ddply and data.table | Markus Gesmann
[**2012.06**](http://www.milanor.net/blog/?p=286) | Access data quickly and easily: data.table package | Anna Longari
[**2012.05**](http://www.r-statistics.com/2012/05/data-table-version-1-8-1-now-allowed-numeric-columns-and-big-number-via-bit64-in-keys/) | data.table 1.8.1 - Now allows numeric columns and big-number (via bit64) in keys!  | Branson Owen
[2012.03](http://feeds.cybaea.net/~r/CybaeaData/~3/xXf6MBgxJM8/R-code-for-Chapter-2-of-Non_Life-Insurance-Pricing-with-GLM.html) | R code for Chapter 2 of Non-Life Insurance Pricing with GLM | Allan Engelhardt
[**2012.02**](http://www.carlboettiger.info/2012/02/12/elegant-fast-data-manipulation-with-data-table.html) | Elegant & fast data manipulation with data.table | Carl Boettiger
[2012.01](http://lamages.blogspot.co.uk/2012/01/say-it-in-r-with-by-apply-and-friends.html) | Say it in R with "by", "apply" and friends | Markus Gesmann
[**2011.08**](http://www.r-statistics.com/2011/08/comparison-of-ave-ddply-and-data-table/) | Comparison of ave, ddply and data.table | Paul Hiemstra
[**2011.04**](http://www.psychwire.co.uk/2011/04/data-aggregation-in-r-plyr-sqldf-and-data-table/) | Data Aggregation in R: plyr, sqldf and data.table | Hayward Godwin
[**2011.03**](http://zvfak.blogspot.co.uk/2011/03/applying-functions-on-groups-sqldf-plyr.html) | Applying functions on groups: sqldf, plyr, doBy, aggregate or data.table ? | altuna
[**2011.03**](http://zvfak.blogspot.com/2011/03/fastish-extraction-of-exon-locations.html) | Fast(ish) extraction of exon locations from a BED12 file using data.table | altuna
[**2011.03**](http://leftcensored.skepsi.net/2011/03/22/data-table-an-r-package-everyone-should-use/) | data.table: an R package everyone should use | Jason
[**2011.02**](http://www.information-management.com/blogs/open_source_R_bygroup_processing_data_management-10019778-1.html) | By-Group Processing, the R data.table and the Power of Open Source | Steve Miller