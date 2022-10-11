I have an issue to install on macOs


 > install.packages("data.table")
trying URL 'https://cran.rstudio.com/bin/macosx/contrib/4.2/data.table_1.14.2.tgz'
Content type 'application/x-gzip' length 2335113 bytes (2.2 MB)
==================================================
downloaded 2.2 MB

The downloaded binary packages are in
	/var/folders/bk/cjvklpjs4rb44zxb8qyxt_q00000gn/T//RtmpqnZ88i/downloaded_packages

>library(data.table)
data.table 1.14.2 using 1 threads (see ?getDTthreads).  Latest news: r-datatable.com
**********
This installation of data.table has not detected OpenMP support. It should still work but in single-threaded mode.
This is a Mac. Please read https://mac.r-project.org/openmp/. Please engage with Apple and ask them for support. Check r-datatable.com for updates, and our Mac instructions here: https://github.com/Rdatatable/data.table/wiki/Installation. After several years of many reports of installation problems on Mac, it's time to gingerly point out that there have been no similar problems on Windows or Linux.
>