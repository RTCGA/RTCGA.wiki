
# Can't install package because can't install dependent `XML` package

Solution is to install `XML` prior individually, and then to install `RTCGA` from github like this:

````{Ruby}
> library(RTCGA)
Error in library(RTCGA) : there is no package called ‘RTCGA’
> library(devtools)
> install_github("MarcinKosinski/RTCGA")
Downloading github repo MarcinKosinski/RTCGA@master
Installing RTCGA
Installing 5 packages: chron, data.table, rvest, selectr, XML
package ‘chron’ successfully unpacked and MD5 sums checked
package ‘data.table’ successfully unpacked and MD5 sums checked
package ‘rvest’ successfully unpacked and MD5 sums checked
package ‘selectr’ successfully unpacked and MD5 sums checked
package ‘XML’ successfully unpacked and MD5 sums checked
Warning: cannot remove prior installation of package ‘XML’
"C:/PROGRA~1/R/R-32~1.0/bin/x64/R" --no-site-file --no-environ --no-save --no-restore CMD INSTALL  \
  "C:/Users/Kamil/AppData/Local/Temp/RtmpQrk9SC/devtoolse087a5d4404/MarcinKosinski-RTCGA-6f13847"  \
  --library="C:/Users/Kamil/Documents/R/win-library/3.2" --install-tests 

ERROR: dependency 'XML' is not available for package 'RTCGA'
* removing 'C:/Users/Kamil/Documents/R/win-library/3.2/RTCGA'
Error: Command failed (1)
> install.packages("XML")
Error in install.packages : Updating loaded packages

Restarting R session...

> install.packages("XML")
Installing package into ‘C:/Users/Kamil/Documents/R/win-library/3.2’
(as ‘lib’ is unspecified)
trying URL 'http://cran.rstudio.com/bin/windows/contrib/3.2/XML_3.98-1.2.zip'
Content type 'application/zip' length 4293522 bytes (4.1 MB)
downloaded 4.1 MB

package ‘XML’ successfully unpacked and MD5 sums checked

The downloaded binary packages are in
	C:\Users\Kamil\AppData\Local\Temp\RtmpgXTaKY\downloaded_packages
> install_github("MarcinKosinski/RTCGA")
Error: could not find function "install_github"
> library(devtools)
> install_github("MarcinKosinski/RTCGA")
Downloading github repo MarcinKosinski/RTCGA@master
Installing RTCGA
"C:/PROGRA~1/R/R-32~1.0/bin/x64/R" --no-site-file --no-environ --no-save --no-restore CMD INSTALL  \
  "C:/Users/Kamil/AppData/Local/Temp/RtmpgXTaKY/devtools205864c95906/MarcinKosinski-RTCGA-6f13847"  \
  --library="C:/Users/Kamil/Documents/R/win-library/3.2" --install-tests 

* installing *source* package 'RTCGA' ...
** R
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded
*** arch - i386
*** arch - x64
* DONE (RTCGA)
> library(RTCGA)
Loading required package: dplyr

Attaching package: ‘dplyr’

The following object is masked from ‘package:stats’:

    filter

The following objects are masked from ‘package:base’:

    intersect, setdiff, setequal, union

Loading required package: RCurl
Loading required package: bitops
Loading required package: rvest
Loading required package: data.table
data.table 1.9.4  For help type: ?data.table
*** NB: by=.EACHI is now explicit. See README to restore previous behaviour.

Attaching package: ‘data.table’

The following objects are masked from ‘package:dplyr’:

    between, last

Loading required package: stringi
Loading required package: assertthat
Loading required package: XML

Attaching package: ‘XML’

The following object is masked from ‘package:rvest’:

    xml


 Welcome to the RTCGA package (ver 1.0).
````