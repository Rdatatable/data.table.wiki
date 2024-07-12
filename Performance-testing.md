This page describes the plan for performance testing.

# atime overview and example

We use atime on GitHub actions for performance testing.
* the action is defined in https://github.com/Rdatatable/data.table/blob/master/.github/workflows/performance-tests.yml 
- the test cases are in https://github.com/Rdatatable/data.table/blob/master/.ci/atime/tests.R 

A performance test template is 
```r
  # Comments with links to related issues/PRs (delete this line)
  # Issue reported in https://github.com/Rdatatable/data.table/issues/4498
  # To be fixed in: https://github.com/Rdatatable/data.table/pull/4501
  "Short test name" = atime::atime_test(
    # arguments (N, setup, expr, pkg.edit.fun) to pass to atime_versions (delete this line)
    N = 10^seq(5, 7),
    setup = {
        L = as.data.table(as.character(rnorm(N, 1L, 0.5)))
        setkey(L, V1)
    },
    expr = {
        x[, .SD]
    },
    Before = "3ca83738d70d5597d9e168077f3768e32569c790" # Parent of the first commit in the PR that fixes the issue (https://github.com/Rdatatable/data.table/commit/3ca83738d70d5597d9e168077f3768e32569c790)
    After = "353dc7a6b66563b61e44b2fa0d7b73a0f97ca461" # Last commit in the PR that fixes the issue (https://github.com/Rdatatable/data.table/pull/4501/commits)
  )
```
Note above that each SHA1 git version is specified with an argument name which will appear in the output, and a comment so we can later understand where the SHA1 came from. 
* If there is a historical commit/PR known to have caused a regression, then use the argument names Before, Regression, Fixed. Before and Fixed should be fast and Regression should be slow.
* If there is no known point in the past which was fast, then use the argument names Fast and Slow. Fast is a new version after the fix, and Slow is an old version before the fix. 

Also you should use data.table:::`[.data.table` instead of `[` because the different versions work by substituting `data.table::` with `data.table.someSHAversion::` (a different package name is created and installed for each version, and to have that package work you need to provide pkg.edit.fun https://github.com/Rdatatable/data.table/blob/master/.ci/atime/tests.R#L43)

# Running locally
  
* To run all performance tests locally on your machine, use `atime::atime_pkg("path/to/data.table")`
* To run a single performance test on your machine, just copy the same arguments as atime_test to atime_versions,
```r
vinfo <- atime::atime_versions(
   pkg.edit.fun = pkg.edit.fun, 
    N = 10^seq(1, 7, by=0.5),
    setup = {
        L = as.data.table(as.character(rnorm(N, 1L, 0.5)))
        setkey(L, V1)
    },
    expr = {
        data.table:::`[.data.table`(L, , .SD)
    },
    Before = "3ca83738d70d5597d9e168077f3768e32569c790", # Parent of the first commit (https://github.com/Rdatatable/data.table/commit/3ca83738d70d5597d9e168077f3768e32569c790) in the PR that fixes the issue 
    After = "353dc7a6b66563b61e44b2fa0d7b73a0f97ca461" # Last commit in the PR (https://github.com/Rdatatable/data.table/pull/4501/commits) that fixes the issue 
)
plot(vinfo)
refs <- atime::references_best(vinfo)
plot(refs)
pred <- predict(refs)
plot(pred)
```
Also is there a historical commit that caused a regression? If so please add that commit with name "Regression"
Otherwise if there is no regression (code was always slow in the past) please change Before to Slow and After to Fast.
I will update the wiki page https://github.com/Rdatatable/data.table/wiki/Performance-testing to document.

# Past issues

Performance testing was done in some cases:

- `dcast` issue [plots](https://github.com/Rdatatable/data.table/pull/5549#discussion_r1042563544) [code](https://github.com/tdhock/atime/blob/da2272a1f5e2b87e7f420644c6fe008ae33cec99/vignettes/data.table.Rmd)
- `:=` issue [plots](https://github.com/Rdatatable/data.table/issues/5424#issuecomment-1197279832) [code](https://github.com/tdhock/atime/blob/c4d658af995badd6f1ceeedc4ca7edfb0dd7082f/vignettes/data.table.Rmd)

The discussions/code above make use of the [atime](https://github.com/tdhock/atime) R package, which can measure time/memory for different versions of `data.table`, so we can use it to compare master to release to PR.

- Michael says that it is important to run perf tests on several platforms - [link](https://github.com/Rdatatable/data.table/pull/5549#discussion_r1041855236) and on GitHub CI as of 2024 we are actually only using Linux.
- The [doc](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources) says that win/mac/linux images are provided by GitHub Actions.

# Related team

A team, [Performance Testers](https://github.com/orgs/Rdatatable/teams/performance-testers) is assigned to one who is actively involved with the performance testing aspects of `data.table`. Responsibilities that fall under this specialized role can include, but are not restricted to:

- Evaluating the scalability of `data.table` functions to track how they perform as datasets grow asymptotically.
- Running comparative performance benchmarks to portray the relative efficiency of operations, i.e., in contrast to other packages that achieve similar functionality as `data.table`.
- Writing open-source material like blog posts to document such (with code to run the benchmarks provisioned therein), as they would tend to be a great resource for the community. Examples: [df-atime-figures](https://tdhock.github.io/blog/2023/dt-atime-figures/), [df-partial-match](https://tdhock.github.io/blog/2023/df-partial-match/)
- Designing test scenarios to measure performance, such as handling large datasets, performing complex queries, having concurrent operations, etc.
- Staying informed with the latest developments in R programming and performance testing methodologies to bring such updates to `data.table`.