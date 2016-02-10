# Boxplots of logarithm of MET gene RNASeq expression for all cancer types

````{R}
library(ggplot2)
library(RTCGA.rnaseq)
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