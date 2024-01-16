This page describes the plan for performance testing.

**Current state and notes**

At present, performance testing is ad-hoc, meaning that it is not systematically done for each PR/release.
However, it has been done in some cases:

- `dcast` issue [plots](https://github.com/Rdatatable/data.table/pull/5549#discussion_r1042563544) [code](https://github.com/tdhock/atime/blob/da2272a1f5e2b87e7f420644c6fe008ae33cec99/vignettes/data.table.Rmd)
- `:=` issue [plots](https://github.com/Rdatatable/data.table/issues/5424#issuecomment-1197279832) [code](https://github.com/tdhock/atime/blob/c4d658af995badd6f1ceeedc4ca7edfb0dd7082f/vignettes/data.table.Rmd)

The discussions/code above make use of the [atime](https://github.com/tdhock/atime) R package, which can measure time/memory for different versions of `data.table`, so we can use it to compare master to release to PR.

- Michael says that it is important to run perf tests on several platforms - [link](https://github.com/Rdatatable/data.table/pull/5549#discussion_r1041855236)
- The [doc](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources) says that win/mac/linux images are provided by GitHub Actions.
- It would be good to have a database of performance tests that could be run for every PR.

**Related roles**

A separate role (namely, 'Performance Testing Manager') would be assigned to one who is actively involved with the performance testing aspects of `data.table`. Responsibilities that fall under this specialized role can include, but are not restricted to:

- Evaluating the scalability of `data.table` functions to track how they perform as datasets grow asymptotically.
- Running comparative performance benchmarks to portray the relative efficiency of operations, i.e., in contrast to other packages that achieve similar functionality as `data.table`.
- Writing open-source material like blog posts to document such (with code to run the benchmarks provisioned therein), as they would tend to be a great resource for the community. Examples: [df-atime-figures](https://tdhock.github.io/blog/2023/dt-atime-figures/), [df-partial-match](https://tdhock.github.io/blog/2023/df-partial-match/)
- Designing test scenarios to measure performance, such as handling large datasets, performing complex queries, having concurrent operations, etc.
- Staying informed with the latest developments in R programming and performance testing methodologies to bring such updates to `data.table`.