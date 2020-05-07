<a href="https://cran.r-project.org/web/checks/check_results_hdd.html"><img src="https://cranchecks.info/badges/flavor/release/hdd" alt="CRAN status"></a>
<a href="https://cran.r-project.org/web/packages/hdd/index.html"><img src="http://www.r-pkg.org/badges/version/hdd" alt="Version"> </a>
<a href="https://ipub.com/dev-corner/apps/r-package-downloads/"> <img src="https://cranlogs.r-pkg.org/badges/hdd" alt = "Downloads"> </a>

Say you're an `R` user and have this 150GB text file containing a great data set, critical for your research. This too large for memory file can hardly be worked with in `R` and you don't want to invest time into a data base management system (DBMS). Scratching your head, you're wondering what to do... That's when the package `hdd` kicks in!

`hdd` offers a simple way to deal with out of memory data sets in `R`. The main functions are `txt2hdd` for importation and the method `[.hdd` for manipulation of the data in a similar way to [data.table](https://github.com/Rdatatable/data.table/wiki).

The idea of `hdd` is very simple and similar to other DBMS: The data sets are located on disk and split into multiple files (chunks), each "workable" in memory. Within `R`, `hdd` data sets look like in-memory and all operations are performed "chunk-wise" behind the scene. No more excuse not to work with large data sets in R!

For a step-by-step example, please see the [walk-through](https://cran.r-project.org/web/packages/hdd/vignettes/hdd_walkthrough.html) ([pdf_version](other/hdd_walkthrough.pdf)).