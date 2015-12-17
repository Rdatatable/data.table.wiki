# Rsession hang
When a data.table with large numbers of columns is queried using .SD, first this takes much longer than just creating the DT (from about a minute to nearly 10 minutes), then after a while R starts running in the background for large period of time (5-10 minutes) even without any command. We can see on the Activity Monitor that the rsession process is on at 100% and RStudio unresponsive. Note that R library is in a custom folder and this happens more often if many queries are done on DT. Tried turning off options(datatable.auto.index=FALSE) to no avail.
Using the latest versions of RStudio (0.99.489), R (3.2.3), and data.table (1.9.6) under OS X 10.9.5 (Mavericks) on x86_64-apple-darwin13.4.0 (64-bit). attached base packages: [1] stats     graphics  grDevices utils     datasets  methods   base     
other attached packages: [1] data.table_1.9.6       microbenchmark_1.4-2.1
loaded via a namespace (and not attached): Rcpp_0.12.2      digest_0.6.8     MASS_7.3-45      chron_2.3-47     grid_3.2.3       plyr_1.8.3       gtable_0.1.2    magrittr_1.5     scales_0.3.0     ggplot2_1.0.1    stringi_1.0-1    reshape2_1.4.1   proto_0.3-10     tools_3.2.3     stringr_1.0.0    munsell_0.4.2    colorspace_1.2-6  

    .libPaths('~/Dropbox/R_packages/library/')    
    require(data.table)
    require(microbenchmark)
    mt=rep(rownames(mtcars)[1:25],20)
    st=rep(state.name,10)
    system.time(data.table(mt=mt,st=st,matrix(sample(1:(30000L*500),30000*500,replace=T),
                                          nrow = 500,ncol = 30000),key='mt')->DT) # 4-5 secs
    system.time(DT[,.SD,by=st][,.(mt,st,V2,V3,V4)]) # 67 to 497 secs - slow, because copying every column to .SD
    microbenchmark(DT[,.SD,by=st,.SDcols= c('V2','V3','V4')]) # 12.9 ns median - fast, because .SD contains only .SDcols
    boxplot(microbenchmark(DT[,lapply(.SD,median),by=.(st,mt),.SDcols= c('V2','V3','V4')], # 19.7 median
               DT[,lapply(.(V2,V3,V4),median),by=.(st,mt)])->res,notch=T) # 21.4 median, significantly higher
    setkey(DT,mt,st) # this command can cause the hang; worse when many other queries are done on DT