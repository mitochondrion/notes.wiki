## Read CSV
```r
data = read.csv("/Some/file.csv", header = TRUE)
```

Pick file:
```r
data = read.csv(file.choose(), header = TRUE)
```

## Install phyloseq
```r
install.packages("BiocManager")
BiocManager::install("phyloseq", version = "3.8")
packageVersion('phyloseq')
```
