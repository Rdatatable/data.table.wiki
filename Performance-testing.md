This page describes the plan for performance testing -- what we do to check that merging a PR will not make the code slower.

# atime overview and example

We use atime on GitHub actions for performance testing.
* the action is defined in https://github.com/Rdatatable/data.table/blob/master/.github/workflows/performance-tests.yml 
- the test cases are in https://github.com/Rdatatable/data.table/blob/master/.ci/atime/tests.R 

When you add a feature PR, you can either add a performance test in the same PR (in which we should see the performance improvement), or in a follow-up PR (easier to review two smaller PRs than one big PR).

A performance test template is 
```r
  # Comments with links to related issues/PRs (delete this line)
  # Issue with FUN short description https://github.com/Rdatatable/data.table/issues/4498
  # Caused by TODO add PR link or delete this line if cause unknown
  # test case adapted from https://github.com/Rdatatable/data.table/pull/4501#issue-625311918 which is the fix PR.
  "Short test name" = atime::atime_test(
    # arguments (N, setup, expr, pkg.edit.fun) to pass to atime_versions (delete this line)
    N = 10^seq(1, 7, by=0.2),
    setup = {
        L = as.data.table(as.character(rnorm(N, 1L, 0.5)))
        setkey(L, V1)
    },
    Slow = "cacdc92df71b777369a217b6c902c687cf35a70d", # Parent of the first commit (https://github.com/Rdatatable/data.table/commit/74636333d7da965a11dad04c322c752a409db098) in the PR (https://github.com/Rdatatable/data.table/pull/4501/commits) that fixes the issue 
    Fast = "353dc7a6b66563b61e44b2fa0d7b73a0f97ca461", # Last commit in the PR (https://github.com/Rdatatable/data.table/pull/4501/commits) that fixes the issue
    expr = {
        data.table:::`[.data.table`(L, , .SD)
    } # expr is the only required argument, so it should be last, so that other arguments may be easily commented.
)
```
Note above that each SHA1 git version is specified with an argument name which will appear in the output, and a comment so we can later understand where the SHA1 came from. 
* If there is a historical commit/PR known to have caused a regression, then use the argument names Before, Regression, Fixed. Before and Fixed should be fast and Regression should be slow.
* If there is no known point in the past which was fast, then use the argument names Fast and Slow. Fast is a new version after the fix, and Slow is an old version before the fix. 
* You can include additional historical references if relevant. For example in https://github.com/Rdatatable/data.table/pull/4501#issuecomment-2226725327 the parent of the first commit was in 2020 (Slower old), and the parent on master of the last commit was in 2024 (Slow new), and the fix was faster than both. So three historical references are relevant (Slower old, Slow new, Fast). But make sure to use the names Slow/Fast, or Before/Regression/Fixed, which are assigned special colors, whereas any other names are shown in grey.
* Historical references must be in non-deleted branches. So please avoid deleting branches that may be relevant for performance tests. If you get an error like below, it means you need to find the relevant PR on github and click "Restore branch" button.
```r
Error in revparse_single(object, branch): Error in 'git2r_revparse_single': Requested object could not be found
 when trying to checkout 353dc7a6b66563b61e44b2fa0d7b73a0f97ca461
```

Also you should use ``data.table:::`[.data.table`(x,i,j)`` instead of `x[i,j]` because atime tests different versions by substituting `data.table::` with `data.table.someSHAversion::` (a different package name is created and installed for each version, and to have that package work you need to provide a special pkg.edit.fun because of the particularities of data.table, https://github.com/Rdatatable/data.table/blob/master/.ci/atime/tests.R#L43)

Also if there is some issue/PR comment with benchmark code that was used to derive the atime test, please include a link, as above `test case adapted from https://github.com/Rdatatable/data.table/pull/4501#issue-625311918 which is the fix PR.`

# Documentation of historical commits 
For each historical commit, make sure the corresponding comment has links to github web pages where we can see where this SHA1 came from. There are two such types of links
* For "Last commit in the PR (PR_LINK) that fixes the issue" (the commit is in a related PR), just provide a link to the PR commits tab page, such as https://github.com/Rdatatable/data.table/pull/4501/commits
  * Can also be "Parent of the commit which caused the regression in the PR (PR_LINK)"
  * Or "Commit which caused the regression in the PR (PR_LINK)"
  * Make sure we can see the commit ID when we go to PR_LINK
* For "Parent of first commit (COMMIT_LINK) in the PR (PR_LINK) which VERBS the issue" (commit is not in a related PR), then COMMIT_LINK should be a link to the commit ID, such as https://github.com/Rdatatable/data.table/commit/74636333d7da965a11dad04c322c752a409db098 
  * For example above we have `Slow = "cacdc92df71b777369a217b6c902c687cf35a70d", # Parent of the first commit (https://github.com/Rdatatable/data.table/commit/74636333d7da965a11dad04c322c752a409db098) in the PR (https://github.com/Rdatatable/data.table/pull/4501/commits) that fixes the issue`
  * Make sure to include a PR_LINK to its commits tab, such as https://github.com/Rdatatable/data.table/pull/4501/commits so we can see that the commit is in that PR. In this case, we see that 74636333d7da965a11dad04c322c752a409db098 is really the first commit in that PR.
  * VERBS should be fixes or causes
  * and the https://github.com/Rdatatable/data.table/commit/74636333d7da965a11dad04c322c752a409db098 page shows that cacdc92df71b777369a217b6c902c687cf35a70d is the parent
  * do not include the link to the same commit ID as in the code, as that does not help understanding how the commit is related to the PR/issue, and it is redundant with the code which already has that ID. For example the code above has `Slow = "cacdc92df71b777369a217b6c902c687cf35a70d"` so it is not necessary to inculde the link `https://github.com/Rdatatable/data.table/commit/cacdc92df71b777369a217b6c902c687cf35a70d`
  * do not include a link which includes data.table/pull/number/commits/sha (does not show parent) instead use data.table/commit/sha because that page shows the parent 
    * https://github.com/Rdatatable/data.table/pull/4501/commits/74636333d7da965a11dad04c322c752a409db098 does not show parent
    * https://github.com/Rdatatable/data.table/commit/74636333d7da965a11dad04c322c752a409db098 does show parent

## Why do we include historical references at all? Don't they just add visual clutter? 

Discussion from https://github.com/Rdatatable/data.table/pull/4501#issuecomment-2227321671

It is true that Slow and Fast (and other historical references) are not strictly necessary to see future regressions, and they could add visual clutter, but they also essential to answer an important question: is the current performance as good/bad (or better than) the bad/good performance we have seen in the past? (at the time the issue was created/fixed)


> the bad performance might still clutter things up in other PRs. After all, we fixed it! ...

you are right about the clutter but the benefit of being able to easily/immediately see the historical references outweighs the drawback of clutter. 

We want to be able to see if future changes undo the historical fix. most of the time all of the different versions in a PR will all be the same as the "Fast" or "Fixed" commit but if there is some difference, we want to be able to easily/immediately see if it is as bad as we saw when the fix PR was merged.

A great example is the setDT performance test, which currently shows the result below. Without the "Slow" reference we may wonder if CRAN is faster or slower than the historical bad performance we had seen in the past. But with that reference it is clear that CRAN performance is the same as the historical bad performance that we are trying to fix. 
![image](https://github.com/user-attachments/assets/b1901a0b-7af9-468c-8d9d-9230be09edb4)

# Can not be run from forks

Any pull request sent from a fork can not be perfomance tested, because the Github action requires permission to create artifacts in the `rdatatable/data.table` repo. So it is normal that the action fails for pull requests from forks.

# Running locally
  
* To run all performance tests locally on your machine, use `atime::atime_pkg("path/to/data.table",".ci")` which will save result figures to the `data.table/.ci/atime` directory -- the main result figure is `tests_all_facet.png`.
* To run a single performance test on your machine, just copy the same arguments as atime_test to atime_versions,
```r
vinfo <- atime::atime_versions(
  pkg.path="path/to/data.table",
  pkg.edit.fun = pkg.edit.fun, 
  N = 10^seq(1, 7, by=0.5),
  setup = {
    L = as.data.table(as.character(rnorm(N, 1L, 0.5)))
    setkey(L, V1)
  },
  expr = {
    data.table:::`[.data.table`(L, , .SD)
  },
  Slow = "cacdc92df71b777369a217b6c902c687cf35a70d", # Parent of the first commit (https://github.com/Rdatatable/data.table/commit/74636333d7da965a11dad04c322c752a409db098) in the PR that fixes the issue 
  Fast = "353dc7a6b66563b61e44b2fa0d7b73a0f97ca461" # Last commit in the PR (https://github.com/Rdatatable/data.table/pull/4501/commits) that fixes the issue 
)
plot(vinfo)
refs <- atime::references_best(vinfo)
plot(refs)
pred <- predict(refs)
plot(pred)
```
Alternatively you can actually evaluate the code in atime/tests.R and then use `do.call` as below
```r
vinfo <- do.call(atime::atime_versions, c(test.list[["setDT improved in #5427"]], pkg.path="path/to/data.table"))
```
Or, since atime-2024.9.23, you can use the code below
```r
pkg.info <- atime::atime_pkg_test_info("path/to/data.table") #meta-data about test cases (not run yet)
one.call <- pkg.info$test.call[["memrecycle regression fixed in #5463"]] #un-evaluated call to atime_versions()
one.result <- eval(one.call) #runs atime_versions()
plot(one.result)
```

# Past issues

Performance testing was done in some cases:

- `dcast` issue [plots](https://github.com/Rdatatable/data.table/pull/5549#discussion_r1042563544) [code](https://github.com/tdhock/atime/blob/da2272a1f5e2b87e7f420644c6fe008ae33cec99/vignettes/data.table.Rmd)
- `:=` issue [plots](https://github.com/Rdatatable/data.table/issues/5424#issuecomment-1197279832) [code](https://github.com/tdhock/atime/blob/c4d658af995badd6f1ceeedc4ca7edfb0dd7082f/vignettes/data.table.Rmd)

The discussions/code above make use of the [atime](https://github.com/tdhock/atime) R package, which can measure time/memory for different versions of `data.table`, so we can use it to compare master to release to PR.

- Michael says that it is important to run perf tests on several platforms - [link](https://github.com/Rdatatable/data.table/pull/5549#discussion_r1041855236) and on GitHub CI as of 2024 we are actually only using Linux.
- The [doc](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources) says that win/mac/linux images are provided by GitHub Actions.

## error for `atime_versions`

If you see an error like below,
```r
vlist <- atime::atime_versions(
  "~/R/data.table",
  setup={
    set.seed(108)
    setDTthreads(1)
    x = data.table(
      value = cumsum(rnorm(N, 0.1)),
      end_window = 1:N + sample(50:500, N, TRUE),
      row = 1:N
    )[
    , "end_window" := pmin(end_window, .N)
    ][
    , "len_window" := end_window-row+1L
    ]
  },
  expr=data.table:::`[.data.table`(x, , data.table:::frollapply(value, len_window, max, adaptive=TRUE, align="left")),
  PR7264="0bf97fce3f4d72a1c32118feb355e37766f134b1",
  beforePR="a850eed4a469b1217ed920e703d876596a237188")

* installing *source* package 'data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1' ...
** this is package 'data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1' version '1.17.99'
** using staged installation

   **********************************************
   WARNING: this package has a configure script
         It probably needs manual configuration
   **********************************************


** libs
using C compiler: 'gcc.exe (GCC) 14.2.0'
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c assign.c -o assign.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c between.c -o between.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c bmerge.c -o bmerge.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c chmatch.c -o chmatch.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c cj.c -o cj.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c coalesce.c -o coalesce.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c dogroups.c -o dogroups.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fastmean.c -o fastmean.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fcast.c -o fcast.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fifelse.c -o fifelse.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fmelt.c -o fmelt.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c forder.c -o forder.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c frank.c -o frank.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fread.c -o fread.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c freadR.c -o freadR.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c froll.c -o froll.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c frollR.c -o frollR.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c frolladaptive.c -o frolladaptive.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fsort.c -o fsort.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fwrite.c -o fwrite.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c fwriteR.c -o fwriteR.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c gsumm.c -o gsumm.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c idatetime.c -o idatetime.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c ijoin.c -o ijoin.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c init.c -o init.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c inrange.c -o inrange.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c mergelist.c -o mergelist.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c nafill.c -o nafill.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c negate.c -o negate.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c nqrecreateindices.c -o nqrecreateindices.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c openmp-utils.c -o openmp-utils.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c programming.c -o programming.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c quickselect.c -o quickselect.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c rbindlist.c -o rbindlist.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c reorder.c -o reorder.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c shift.c -o shift.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c snprintf.c -o snprintf.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c subset.c -o subset.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c transpose.c -o transpose.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c types.c -o types.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c uniqlist.c -o uniqlist.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c utils.c -o utils.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c vecseq.c -o vecseq.o
gcc  -I"c:/PROGRA~1/R/R-45~1.1/include" -DNDEBUG     -I"C:/rtools45/x86_64-w64-mingw32.static.posix/include"   -fopenmp   -O2 -Wall -std=gnu2x  -mfpmath=sse -msse2 -mstackrealign   -c wrappers.c -o wrappers.o
gcc -shared -s -static-libgcc -o data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1.dll tmp.def assign.o between.o bmerge.o chmatch.o cj.o coalesce.o dogroups.o fastmean.o fcast.o fifelse.o fmelt.o forder.o frank.o fread.o freadR.o froll.o frollR.o frolladaptive.o fsort.o fwrite.o fwriteR.o gsumm.o idatetime.o ijoin.o init.o inrange.o mergelist.o nafill.o negate.o nqrecreateindices.o openmp-utils.o programming.o quickselect.o rbindlist.o reorder.o shift.o snprintf.o subset.o transpose.o types.o uniqlist.o utils.o vecseq.o wrappers.o -fopenmp -lz -LC:/rtools45/x86_64-w64-mingw32.static.posix/lib/x64 -LC:/rtools45/x86_64-w64-mingw32.static.posix/lib -Lc:/PROGRA~1/R/R-45~1.1/bin/x64 -lR
mv data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1.dll data_table.dll
installing to C:/Users/hoct2726/AppData/Local/R/win-library/4.5/00LOCK-data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1/00new/data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1/libs/x64
** R
** inst
** byte-compile and prepare package for lazy loading
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
Error: package or namespace load failed for 'data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1' in library.dynam(lib, package, package.lib):
 DLL 'data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1' not found: maybe not installed for this architecture?
Error: loading failed
Execution halted
ERROR: loading failed
* removing 'C:/Users/hoct2726/AppData/Local/R/win-library/4.5/data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1'
Error in atime_versions_install(Package, normalizePath(pkg.path), new.Package.vec,  : 
  "c:/PROGRA~1/R/R-45~1.1/bin/R" CMD INSTALL -l "C:/Users/hoct2726/AppData/Local/R/win-library/4.5" "C:\Users\hoct2726\AppData\Local\Temp\Rtmpghpffd\file3dfc43fd3793/data.table.0bf97fce3f4d72a1c32118feb355e37766f134b1" returned error status code 1
Timing stopped at: 0.45 1.5 52.41
```
it means that R is looking for a DLL for the modified `data.table` package, for a specific version, but it can't find it.
The fix is to provide `pkg.edit.fun` which is defined here https://github.com/Rdatatable/data.table/blob/master/.ci/atime/tests.R

## Requested object could not be found

When running `atime_versions` to prototype a new performance test, as in the code below:
```r
## Adapted from https://github.com/Rdatatable/data.table/issues/6662#issue-2737165196
alist <- atime::atime_versions(
  "~/R/data.table",
  pkg.edit.fun = function(old.Package, new.Package, sha, new.pkg.path) {
    pkg_find_replace <- function(glob, FIND, REPLACE) {
      atime::glob_find_replace(file.path(new.pkg.path, glob), FIND, REPLACE)
    }
    Package_regex <- gsub(".", "_?", old.Package, fixed = TRUE)
    Package_ <- gsub(".", "_", old.Package, fixed = TRUE)
    new.Package_ <- paste0(Package_, "_", sha)
    pkg_find_replace(
      "DESCRIPTION",
      paste0("Package:\\s+", old.Package),
      paste("Package:", new.Package))
    pkg_find_replace(
      file.path("src", "Makevars.*in"),
      Package_regex,
      new.Package_)
    pkg_find_replace(
      file.path("R", "onLoad.R"),
      Package_regex,
      new.Package_)
    pkg_find_replace(
      file.path("R", "onLoad.R"),
      sprintf('packageVersion\\("%s"\\)', old.Package),
      sprintf('packageVersion\\("%s"\\)', new.Package))
    pkg_find_replace(
      file.path("src", "init.c"),
      paste0("R_init_", Package_regex),
      paste0("R_init_", gsub("[.]", "_", new.Package_)))
    # allow compilation on new R versions where 'Calloc' is not defined
    pkg_find_replace(
      file.path("src", "*.c"),
      "\\b(Calloc|Free|Realloc)\\b",
      "R_\\1")
    pkg_find_replace(
      "NAMESPACE",
      sprintf('useDynLib\\("?%s"?', Package_regex),
      paste0('useDynLib(', new.Package_))
  },  
  Fast="ee44ef45814115003d1499284227af6f5e487ad3",# Last commit in the PR (https://github.com/Rdatatable/data.table/pull/6679/commits) that implemented the new feature.
  Slow="4a2474b59637aad9e032b1eaee6e9bdcfc4df949",# Parent of the first commit (https://github.com/Rdatatable/data.table/commit/60828522cb1dbf696ce32a7323464d9d8870b9f6) in the PR (https://github.com/Rdatatable/data.table/pull/6679/commits) that implemented the new feature.
  setup={
    set.seed(1234)
    DT <- data.table(x=runif(N),y=runif(N))
  },
  expr=data.table:::sort_by.data.table(DT, ~ x + y))
```
it is possible to get an error like below:
```
Error in value[[3L]](cond) : 
  Error in revparse_single(object, branch): Error in 'git2r_revparse_single': Requested object could not be found

 when trying to checkout ee44ef45814115003d1499284227af6f5e487ad3
Timing stopped at: 0.48 1.15 4.38
```
This indicates that the commit can not be found in the git repo. In this case the commit is the Fast commit, in the PR which implemented the new feature.
This happens because for most branches, `data.table` devs will click on the "Delete branch" button on the PR page, after merging the PR.
The fix is to go to the PR page, and click the "Restore branch" button.
If you don't know what branch it is, then you can go to the commit page, <https://github.com/Rdatatable/data.table/commit/ee44ef45814115003d1499284227af6f5e487ad3> in this example, and there should be a link to the corresponding PR, as shown below.
<img width="857" height="347" alt="image" src="https://github.com/user-attachments/assets/c2456ce1-246e-4ec2-b2bc-5c2543fbe0c5" />

# Related team

A team, [Performance Testers](https://github.com/orgs/Rdatatable/teams/performance-testers) is assigned to one who is actively involved with the performance testing aspects of `data.table`. Responsibilities that fall under this specialized role can include, but are not restricted to:

- Evaluating the scalability of `data.table` functions to track how they perform as datasets grow asymptotically.
- Running comparative performance benchmarks to portray the relative efficiency of operations, i.e., in contrast to other packages that achieve similar functionality as `data.table`.
- Writing open-source material like blog posts to document such (with code to run the benchmarks provisioned therein), as they would tend to be a great resource for the community. Examples: [df-atime-figures](https://tdhock.github.io/blog/2023/dt-atime-figures/), [df-partial-match](https://tdhock.github.io/blog/2023/df-partial-match/)
- Designing test scenarios to measure performance, such as handling large datasets, performing complex queries, having concurrent operations, etc.
- Staying informed with the latest developments in R programming and performance testing methodologies to bring such updates to `data.table`.