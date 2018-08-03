## Download and Setup of Inquisit Lab

1. Navigate to the Millisecond website: https://www.millisecond.com/products/inquisit5/laboverview.aspx
2. Download inquisit Lab 5 (free 30 day trial) for your respective computer operating system 
3. After installation, ensure the program was downloaded and set up in the Applications directory of the computer


## Setting up Script directory with grader, task scripts, and output directories for participant data 

1. Clone or download 
1. Under the main [master repository]((https://github.com/daelsaid/vmreact)) click the green button "clone or download". 
2. Click Download Zip-- this will likely save in your downloads folder. Move it to the desktop and unzip the folder

## **VMREACT folder**
1. Rename downloaded folder to vmreact
2. open up a terminal window and type the following:

_cd [path to vmreact folder on desktop]_

_pwd_ [type pwd to get your current working directory]

4. open the script named vmreact_local_lab_main_workflow_all_sites.sh in any text editor
5. Change the following variables that are defined at the top of the script: 


#path to grader script
grader_script="/Users/_[your computer's name]_/Desktop/vmreact/vmreact-master/vmreact_local_lab_workflow/scripts/grader/"

#main inquisit directory
inquisit_dir='/Users/_[your computer's name]_/Desktop/vmreact/vmreact_local_lab_main_workflow_all_sites.sh

## TO RUN:
1. open terminal
2. drag full_inquisit_wkflw_all_sites.sh  into a terminal window (enter the appropriate arguments as noted in the readme and usage function).
3. Task runs, reorganizes data, converts to CSV/readable format and scores everything. 