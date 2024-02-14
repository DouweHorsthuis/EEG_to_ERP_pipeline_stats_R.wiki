# Documentation for using the EEG to ERP pipeline

This EEG pipeline is made to analyze data collected with a biosemi
system, using however many channels you want. There are several cleaning
steps (e.g. channel rejection, ICA, epoch rejection) after which stats
can be done using R studio. It is scalable to multiple groups and
variables such as filter strength, and rejection thresholds are
changeable, but are pre-tested and worked for multiple publications.

-   [Matlab](https://www.mathworks.com/)
-   [EEGlab](https://sccn.ucsd.edu/eeglab/index.php)
-   [ERPlab](https://github.com/lucklab/erplab) (EEGlab plugin)
-   [Rstudio](https://www.rstudio.com/)

### Visual representation of the pipeline {#visual-representation-of-the-pipeline}

![](https://github.com/DouweHorsthuis/EEG_to_ERP_pipeline_stats_R/blob/main/images/Procesflow.png)

