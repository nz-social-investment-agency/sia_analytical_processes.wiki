# Git and Version Control Workshop Notes

This page contains the notes for the *How to Workshops* that SIA runs. It is a one hour subset of the full version of commands shown on the [Version Control with Git page]( https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html).

## Trainer Setup
Before starting this workshop you will need to create a toy version of the SIAL. This will mean that the team can experiment with a repo without the worry of mucking it up. At the end of this workshop the repo is deleted.

1. Use the steps shown [here]( https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#setting_up_a_new_repository) to create a new repo called `git_training`.
2. Go to the [SIAL repo]( https://github.com/nz-social-investment-agency/social_investment_analytical_layer) and download the zip file if you don’t have one already. Unzip this file so you can access the contents within it.
3. Use Ctrl + click to select and then copy and paste the following: the folders, readme, licence, contributing and change log (**don’t do Ctrl + A otherwise you will copy the hidden .git folder which has all the versioning info for the actual SIAL**)

## Attendee Setup
Before coming to this workshop you must have Git installed on your machines. You can do this by following the instructions [here]( https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#the_basics). Please ensure that your config files are set up so that you are ready to push changes through to GitHub. Info on setting the config are found [here](https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#setting_up_git_on_your_machine) with [troubleshooting](https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#troubleshooting_-_cannot_connect) also available.

## Overview
Version control allows for a team to collaborate on code without overwriting changes and allows people to track how the code evolved. It makes it very easy to create and move between different versions of your code, flag issues or enhancements for the code and so on.

## Practice
### What does the git work flow look like?
[Get the team to navigate to the [Git workflow section](https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#git_workflow) and step them through it]

### How do we create a repository
1. Go to Social Investment Agency GitHub page and make sure you are signed in.
2. Click on the new button. Scroll down to the bottom and look for the private/public radio button, the README check box and the license drop down.

Key things not to forget
* Private repo to start
* README
* License (Usually GNU GPLv3)

Full details on creating repositories can be found [here](https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#setting_up_a_new_repository).

### How do we clone a repository?
[Put on the whiteboard the name of the repository we are going to clone]

Use 

`cd /c/NotBackedUp`

`git clone https://github.com/nz-social-investment-agency/git_training.git`

For future reference, to clone a repository refer to our [version control with git page](https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#cloning_a_repository).

### How do we make changes and push them through to remote
Have a look at the following [link]( https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#pushing_your_changes_to_github).

When you are ready put your hand up. We will have a go at pushing changes through one at a time so that we don’t have to worry about the concept of merging just yet.

Before starting check you have the latest version of master 

`git pull origin master`

[Give a list of files we will modify so that each person has an opportunity to experiment without the hassle of dealing with merging. It is probably easiest to print these off so people can look at them. They are shown in the appendix at the bottom of this page.]

### Compliance
Explain that we need to create copies of these repos in our document management system. Get them to open up `qA537714` by using the search function. Click on the magnifying glass in the document management system, search for files, check the box that allows you to search the metadata and specify the object id.

### While others are waiting

#### Renaming files
Renaming via the file explorer and renaming a file will mean Git will treat the original file as deleted and the renamed file as a new file. This can be problematic because it creates a break in the history of the file rather than noting the file has been renamed

[Get them to navigate to the [renaming files section](https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#renaming_files)]

[Get them to rename CHANGELOG.txt to CHANGELOG2.txt]

#### Tagging
Tags are references that point to a particular commit. We make so many changes it is easier to refer to version 1.0.0 etc. We will look at the SIAL to see tags in action. 

[Get them to navigate to the [SIAL repo](https://github.com/nz-social-investment-agency/social_investment_analytical_layer) notice the README has a badge with the tag on it]

Scroll up to the top of the page again. You will see that there are several releases. Click on release. You can see the version number, the SHA number and the commit date.

For more info on how to create the tags refer to the [tagging section](https://nz-social-investment-agency.github.io/sia_analytical_processes/output/git_version_control.html#tagging_your_repository)

## Appendix
These pieces can be cut up and given to people attending the workshop

### Person 1
`git pull origin master`

Go to the README – change the README header from Social Investment Analytical Layer to: Git Training

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 2
`git pull origin master`

Go to the README – change the line below the title from Standardised tables for doing cross agency work in the IDI. Refer to CHANGELOG.md for summary of changes. to: A repository to practice git commands on safely.

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 3
`git pull origin master`

Go to the README –delete the folder description section in the README

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 4
`git pull origin master`

Go to the README – delete the prerequisite section

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 5
`git pull origin master`

Go to the README – delete the output section

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 6
`it pull origin master`
Go to the README – delete the installation section

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 7
`git pull origin master`
Go to the README – delete the uninstall section

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 8
`git pull origin master`

Go to the README – delete the known issues section

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`

### Person 9
`git pull origin master`

Go to the README – delete the getting help section

`git status`

`git add .`

`git commit –m “updated readme”`

`git push origin master`


