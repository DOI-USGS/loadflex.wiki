All Macs users?: You might need to specify type="source" in your call to install.packages. Like this:
```{r}
install.packages(c("smwrData", "smwrBase", "smwrGraphs", "smwrStats", 
"smwrQW", "rloadest"), repos=c("http://owi.usgs.gov/R", 
"http://cran.us.r-project.org"), dependencies=TRUE, type="source")
```
Please email us with feedback on how this works for you - we don't use Macs and want to be sure that you and other Mac users are having success with this installation.

Macs running Mavericks: You need gfortran-4.8 to install smwrStats (a dependency of rloadest and therefore loadflex). Other users have discovered that this is not properly installed/linked for them. A solution that has worked is to run these lines from the terminal:
```{bash}
curl -O http://r.research.att.com/libs/gfortran-4.8.2-darwin13.tar.bz2
sudo tar fvxz gfortran-4.8.2-darwin13.tar.bz2 -C /
```
(The above lines come from http://www.thecoatlessprofessor.com/programming/rcpp-rcpparmadillo-and-os-x-mavericks-lgfortran-and-lquadmath-error/ and http://stackoverflow.com/questions/23916219/os-x-package-installation-depends-on-gfortran-4-8 ) Again, email feedback welcome!