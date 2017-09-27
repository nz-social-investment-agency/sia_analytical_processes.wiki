*Page Under Construction*

Overviews and instructions on how to install and run the SIDF are found in the [SIDF README](https://github.com/nz-social-investment-agency/social_investment_data_foundation).

This page contains the notes for the *How to Workshops* that SIA runs.

# SIDF Workshop Notes

## Overview
Social Investment Data Foundation – is a set of scripts designed to create an analysis-ready dataset. By specifying a group of people to analyse and a set of arguments to specify what variables are created, building datasets ready to analyse can be accomplished in under a day.

[Put on whiteboard] 
### What does an analysis dataset contain?
* Characteristics (gender, age, ethnicity, iwi and so on)
* Service metrics such as cost and duration (this is where the SIAL comes in)
* Outcome variables that involve complex logic that don’t fit into the above two categories
    * Highest qualification
    * Household composition
    * Mother smokes
    * Potentially avoidable hospitalisations
    * Te reo speaker
    * Age a first birth
    * Contact records
    * Diabetes
    * Disability needs
    * ECE participation
    * Frequency of address changes
    * Household composition
    * Mental health and addiction indicator
    * Social housing indicator
    * Before school check scores
    * And potentially others

### What is the output from the data foundation
Based on parameters you specify in a control script a series of tables will be created. These tables will have names such as:

**SI_PD_COHORT_CHAR** – characteristics as per the data foundation

**SI_PD_COHORT_CHAR_EXT** – any extensions you made to the standard SI_PD_COHORT_CHAR table

**<sial_table>_RLPW** – service metric tables in a wide table format (long tables have _RLPL suffix)

Outcomes tables don’t have standard names. If it is not one of the above tables or the control file or cohort table then it is an outcomes table

**Note:** A single analysis-ready table is not created as the control script has the potential to create thousands of variables which is not useful for analysis. It was decided that the user should determine what variables they want so the final joins to create a single analysis-ready dataset are left to the used.

### What are some examples of column names?

**Characteristics** have intuitive names such as snz_sex_code, as_at_age and so on

**Service metrics** use a code based system of naming. This is best illustrated with an example.

A sample of a SIAL table is shown below

| snz_uid | department | datamart | subject_area | start_date | end_date   | cost   | event_type |
| --------| -----------| ---------| -------------| -----------| -----------|--------|------------|
| 1234    | MSD        | BEN      | T1           | 01/01/2013 | 31/12/2013 | 987.65 | JSS        |
| 1234    | MSD        | BEN      | T1           | 30/06/2014 | 31/12/2014 | 123.45 | JSS        |

The SIAL tables are summarised to create a series of service metrics that use the following notation

