*page under construction*

Overviews and instructions on how to use the SIA repo template are found in the [README](https://github.com/nz-social-investment-agency/sia_repo_template/blob/master/README.md).

This page contains the notes for the *How to Workshops* that SIA runs.

# Using the SIA Repo Template
## Overview
Why do we have a template?

The purpose of this repo is to ensure that any IDI project that is started that depends on other repositories has all the necessary macros available (and the relevant versions of the macros). Dependence on other repositories is managed via a concept called submodules. 
It also has
* Standard parts of the readme populated
* Standard headers for R, SAS and SQL scripts
so there are no excuses for not having headers now :)

## What does the file structure look like?
Note we have the superset structure it is expected that you will delete the ones you do not want

[Have them look at the folders on GitHub]

**docs:** This folder contains relevant documentation.

**examples:** This folder contains an example for training purposes.

**include:** This folder contains generic formatting scripts - gradually being deprecated.

**lib:** This folder is used to refer to reusable code that belongs to other repositories.

**logs:** This folder is used to store the output logs that SAS generates. This is used for the cross agency outcomes that have a lot of code to run.

**output:** This folder is used to store analytical output such as Excel tables and graphics.

**rprogs:** This folder contains R scripts (both a main script and functions).

**sasautos:** This folder contains SAS macros. All scripts here will be loaded into the SAS environment during the running of setup in the main script.

**sasprogs:** This folder contains SAS programs. The main script that builds the dataset is located in here as well as well as other SAS scripts that are not macros.

**unittests:** This folder contains unit tests for those who wish to debug the code.

## What files are already in this template repo?

[show the sql example]

[show that the readme is already pre-populated]

# What should I do when I first start a project?
