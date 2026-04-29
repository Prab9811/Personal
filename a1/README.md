# Assignment 1

Note: Otherwise just use Rstudio and Knit to HTML

## Prereqs
### Install R on linux
https://cran.r-project.org/bin/linux/ubuntu/#user

### Install rmarkdown package
In R terminal:
```
install.packages("rmarkdown", repos = "https://cloud.r-project.org")
```

To verify, still in R:
```
library(rmarkdown)
rmarkdown::pandoc_available()
```

## Make commands

Build (Generates HTML from .Rmd):
```
make
```

Force rebuild:
```
make force
```

Clean:
```
make clean
```
