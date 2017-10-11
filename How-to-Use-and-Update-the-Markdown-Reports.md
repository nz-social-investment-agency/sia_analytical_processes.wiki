This page contains the notes for the How to Use and Update the Markdown Reports specifically for SIA projects. Note that the theme and colours for the reports are based on SIA colours. The report is created using R programming.

## Pre-Requisites
*  Ensure that library (rmarkdown) and the SIA toolbox has been installed in your R environment before you start. Details regarding how to install packages/libraries in R please go to [guide](https://www.youtube.com/watch?v=3RWb5U3X-T8).

*  An example of the folder structure of an R markdown report is in [SIA tool box](https://github.com/nz-social-investment-agency/SIAtoolbox).

*  Brief understanding on how R markdown works - please go to [page](http://rmarkdown.rstudio.com/lesson-2.html)

## How to Start?
1. Using the example structure, start first with the file **data_query.sql**. This is where you write your desired SQL code to call upon the dataset of interest you wish to report on. An example of the SQL script is seen below.
```sql
select 
  top 1000 *, 
  'Population of interest' as pop_ind 
from
  [IDI_Sandpit].[DL-MAA2016-15].[respop_2013_truancy_8to14] 
  
union all 

select 
  top 2000 *, 
  'Comparison population' as pop_ind 
from 
  [IDI_Sandpit].[DL-MAA2016-15].[respop_2013_truancy_8to14]
```
2. Modify the **siu_setup.R**  in the rprogs folder using R studio only if you are not using the IDI_Sandpit to store your datasets -

```r
###Create connection string function - courtesy: Cristopher Ball
set_conn_string <- function(db="IDI_Sandpit")...

##Create
```
OR if you would like to change the colours and theme used for the report, by default it is using the SIU theme colours

```r
###theme_siu###
theme_siu <- function(base_size=12,base_family="")
  {
    half_line<-base_size/2
```
