Glossary
========

-   **KEY**
-   **COMPOSITE KEY**

Key Setting
===========

You can set keys on data.tables to facilitate joins, improve querying speed, and to sort your data. There are two ways of setting keys `setkey()` and `set2key()`.

`setkey()`
----------

`setkey()` assigns a key and performs physical sorting on the table.

``` r
library(data.table)
irisDT<-setDT(copy(iris))
head(irisDT)
```

    ##    Sepal.Length Sepal.Width Petal.Length Petal.Width Species
    ## 1:          5.1         3.5          1.4         0.2  setosa
    ## 2:          4.9         3.0          1.4         0.2  setosa
    ## 3:          4.7         3.2          1.3         0.2  setosa
    ## 4:          4.6         3.1          1.5         0.2  setosa
    ## 5:          5.0         3.6          1.4         0.2  setosa
    ## 6:          5.4         3.9          1.7         0.4  setosa

``` r
setkey(irisDT,Sepal.Length)
head(irisDT)
```

    ##    Sepal.Length Sepal.Width Petal.Length Petal.Width Species
    ## 1:          4.3         3.0          1.1         0.1  setosa
    ## 2:          4.4         2.9          1.4         0.2  setosa
    ## 3:          4.4         3.0          1.3         0.2  setosa
    ## 4:          4.4         3.2          1.3         0.2  setosa
    ## 5:          4.5         2.3          1.3         0.3  setosa
    ## 6:          4.6         3.1          1.5         0.2  setosa

It's possible to make a composite key:

``` r
setkey(irisDT, Sepal.Length, Sepal.Width)
head(irisDT)
```

    ##    Sepal.Length Sepal.Width Petal.Length Petal.Width Species
    ## 1:          4.3         3.0          1.1         0.1  setosa
    ## 2:          4.4         2.9          1.4         0.2  setosa
    ## 3:          4.4         3.0          1.3         0.2  setosa
    ## 4:          4.4         3.2          1.3         0.2  setosa
    ## 5:          4.5         2.3          1.3         0.3  setosa
    ## 6:          4.6         3.1          1.5         0.2  setosa

The `setkey()` function takes named arguments but sometimes you may want to dynamically pass in column names. For this you can use the "v" variant `setkeyv()`:

``` r
key<-c("Sepal.Width","Sepal.Length")
setkeyv(irisDT,key )
head(irisDT)
```

    ##    Sepal.Length Sepal.Width Petal.Length Petal.Width    Species
    ## 1:          5.0         2.0          3.5         1.0 versicolor
    ## 2:          6.0         2.2          4.0         1.0 versicolor
    ## 3:          6.0         2.2          5.0         1.5  virginica
    ## 4:          6.2         2.2          4.5         1.5 versicolor
    ## 5:          4.5         2.3          1.3         0.3     setosa
    ## 6:          5.0         2.3          3.3         1.0 versicolor



------------------------------------------------------------------------

[Rmd file](https://gist.github.com/stephlocke/dcb5f0dad688b69afb712f7c55824eea)