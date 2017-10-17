This page contains the notes for the How to Use and Update the Markdown Reports specifically for SIA projects. Note that the theme and colours for the reports are based on SIA colours. The report is created mainly using R programming.

## Pre-Requisites
*  Ensure that library (rmarkdown) has been installed in your R environment before you start. Details regarding how to install packages/libraries in R please go to [guide](https://www.youtube.com/watch?v=3RWb5U3X-T8).

*  An example of the folder structure of an R markdown report has been downloaded in your directory. The source of this is at the [SIA tool box page](https://github.com/nz-social-investment-agency/SIAtoolbox).

*  Want to know more about what R markdown is?  - please go to [page](http://rmarkdown.rstudio.com/lesson-2.html)


## How to start? ---Installing R markdown and saving a skeleton structure ---
1. Open you R studio session and load *library(rmarkdown)* and *library(SIAtoolbox)*

2. Go to File > New File > R Markdown

3. Click 'From Template' and select 'SIA Report Template' . See example below:
![Screenshot0](https://github.com/nz-social-investment-agency/sia_analytical_processes/blob/master/resources/report.png)

4. Decide the name of the folder and where you would like to save the location of the files.


## ---The 6 core components ---beware some coding required here ---
1. Go to the saved location of the r markdown folder you have created and start first with the file **data_query.sql**. This is where you write your desired SQL code to call upon the dataset of interest you wish to report on. An example of the SQL script is seen below.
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
use pop_ind as a distinction population you would wish to compare and do your analysis with.

2. Modify the **siu_setup.R**  in the rprogs folder using R studio. This is only if you are not using the IDI_Sandpit to store your datasets -

```r
###Create connection string function - courtesy: Cristopher Ball
set_conn_string <- function(db="IDI_Sandpit")...
```
OR if you would like to change the colours and theme used for the report, by default it is using the SIA theme colours

```r
###theme_siu###
theme_siu <- function(base_size=12,base_family="")
  {
    half_line<-base_size/2 ...
```

3. Leave the current functions in the **sia_rmd_functions.R** in the rprogs folder. Currently there are bar, line and table functions in there which will be used in the **siu_rmd_outcome_functions.R**. If you would like to add more graphical functions here, you may do so.

4. To preprocess your data into bands, groups and levels - modify the **preprocessing_demo.R**, depending on what data you have in your dataset
```r
###Renaming and deriving new vars etc.

analysis_dataset <- tmp %>%
  rename(
    ethnicity = ethnicity_name
    ,region = region_name
    ,gender = sex_name
  ) %>%
  mutate(
    ## Reorder pop_ind
    pop_ind = factor(pop_ind, levels = c('Population of interest', 'Comparison population'))
    ,region = stringr::str_replace(region, " Region", "")
    ,region_collapse = ifelse(as.character(region) %in% c('Tasman', 'Nelson', 'Marlborough',
                                                          'West Coast', 'Southland', 'Otago'),
                              "Rest of South Island", as.character(region))
    # ,cyf_abuse = ifelse(cyf_abuse_2yrs_flag == 1, "Yes", "No")
    # ,cnp_event = ifelse(cyf_cnpevent_2yrs_flag == 1, "Yes", "No")
    # ,yju_event = ifelse(cyf_yjuevent_2yrs_flag == 1, "Yes", "No")
    #
    # ,no_phoenrol_ind_2yrs = ifelse(pho_enrolled_flag == 0, "Yes", "No")

    ,dep_index = factor(dep_index)
  )
```
5. To modify the plots and tables content of the report, add or change **siu_rmd_outcome_functions.R** by creating specific functions of interests. The structure of these outcomes are quite straightforward, however the user decides on how each analysis is displayed using functions from **sia_rmd_functions.R** , i.e bar, line or chart . An example:

```r
## Age
age_chunk <- function(){
  
  df_rr3 <- pop_counts_rr3("age")
  
  plt <- df_rr3 %>% ggplot_siu_line("age", "prop", "pop_ind", "Age", "Proportion")
  
  tb <- df_rr3 %>% siu_rmd_table("age")
  
  return(list(plot = plt, table = tb))
  
} 
```

6. (Optional) - If you are a CSS savy person, you could modify the look of the report using the file **report.css** - here is an example of the css code

```css
#header {
   background-color:#F47C20;
   /*opacity:0.8;*/
   background-image:url(./sia_logo.svg);
   background-repeat: no-repeat;
   background-position: 107%;
   background-size: 30%;
   color: white;
   border-radius: 5px;
   padding-left: 10px;
   padding-bottom: 5px;
}

.title {
  padding-top: 15px;
  padding-left: 10px;
  padding-right: 20%;
}

.active.list-group-item, .active.list-group-item:focus, .active.list-group-item:hover {
  background-color: #F47C20;
  border-color: #fff;
}
``` 

## Compiling all 6 components and Kniting into HTML

1. Open the **xxx.Rmd** file in R studio, where xxx is the name of the r markdown file you have created.

![Screenshot](https://github.com/nz-social-investment-agency/sia_analytical_processes/blob/master/resources/Rmd.PNG)

2. Follow the instructions on what is needed before 'Knitting' the template. Most of the work already has been done through the 6 components pre-requisite above. 
```r

## Template instructions/to dos (delete me)

* Rename title (above)
* Update tracking number at the bottom
* Update/remove all placeholders (e.g. the 99999 values in the example commentary)
```
3. Modify the context of the report based on what you intend to report

4. Add in desired chunks of plots into the Rmd file which looks like this.

```r
#### Gender

```{r gender, echo = FALSE}
gender_chunk()$plot
gender_chunk()$table
```

5. Add the SIA tracking number at the end base on project

6. Click Knit to HTML 
![Screenshot2](https://github.com/nz-social-investment-agency/sia_analytical_processes/blob/master/resources/knit.png)

7. Do whatever you can to make it work - clear cache, jump on one leg, push ups - if it works Hooray else repeat step 6

## Exercises - Practice you know makes...
1. Run the template of markdown report using R studio in your own folder - you can call the file and folder whatever you wish. Knit and Run the template report and admire for a while what you have created.

2. Modify the template by
- removing the (delete me) 
- Adding in your own context (in .rmd) 
- Having a population count variable which is used in the report i.e there are 999 total XXX people in this population,
i.e use in.rmd
```r
# pop_cnt <- analysis_dataset %>%
#   filter(pop_ind == "XXX") %>%
#   count() %>%
#   as.data.frame() %>%
#   rrn(3) %>%
#   prettyNum(big.mark = ",")

There are **`r pop_cnt`** total people
```
- Changing the colours rather then grey and black in the graphs (see setup.R)
- Add a chart and table in the markdown report , for CYF abuse events (modify both .rmd , sia_rmd_outcome_chunks.R and preprocess_demo.R)

3. (Advance/Optional) Take one of the iwi reports in the markdown report folder in the SIA IDI environment. Create a report based on another iwi not covered in there - if you want change the outlook of the report in terms of css / colours. Add in outcome chunk of listed offence in the last 2 years.