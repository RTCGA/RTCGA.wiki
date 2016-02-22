# Boxplots of logarithm of MET gene RNASeq expression for all cancer types

````{R}
install.packages('devtools')
devtools::install_github('RTCGA/RTCGA') # install RTCGA from github 
library(RTCGA)
installTCGA() # install data packages from github
# you can install only RTCGA.rnaseq with installTCGA('RTCGA.rnaseq')

# load packages that are needed to munge data and visualize them
library(ggplot2)
library(dplyr)
# if you don't have them then you should install them from CRAN
# install.packages(c("ggplot2", "dplyr"))

# load RTCGA.rnaseq package to vizualize RNASeq
library(RTCGA.rnaseq)
# perfrom plot
expressionTCGA(ACC.rnaseq, BLCA.rnaseq, BRCA.rnaseq, 
					 CESC.rnaseq, CHOL.rnaseq, COAD.rnaseq,
					 COADREAD.rnaseq, DLBC.rnaseq, ESCA.rnaseq,
					 GBMLGG.rnaseq, GBM.rnaseq, HNSC.rnaseq, KICH.rnaseq,
					 KIPAN.rnaseq, KIRC.rnaseq, KIRP.rnaseq, LAML.rnaseq,
					 LGG.rnaseq, LIHC.rnaseq, LUAD.rnaseq, LUSC.rnaseq,							 
					 OV.rnaseq, PAAD.rnaseq, PCPG.rnaseq, PRAD.rnaseq,						 
					 READ.rnaseq, SARC.rnaseq, SKCM.rnaseq, STAD.rnaseq,							 
					 STES.rnaseq, TGCT.rnaseq, THCA.rnaseq, THYM.rnaseq,
					 UCEC.rnaseq, UCS.rnaseq, UVM.rnaseq,
					 extract.cols = "MET|4233") %>%
	rename(cohort = dataset,
				 MET = `MET|4233`) %>%	
	filter(substr(bcr_patient_barcode, 14, 15) == "01") %>% #cancer samples
	ggplot(aes(y = log1p(MET),
						 x = reorder(cohort, log1p(MET), median),
						 fill = reorder(cohort, log1p(MET), median))) + 
	geom_boxplot() +
	theme_RTCGA() +
	coord_flip()
````

![](https://raw.githubusercontent.com/RTCGA/RTCGA/master/devel/graphs/rnaseq.png)