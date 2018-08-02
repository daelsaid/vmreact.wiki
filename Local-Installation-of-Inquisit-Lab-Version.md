## Download and Setup of Inquisit Lab

1. Navigate to the Millisecond website: https://www.millisecond.com/products/inquisit5/laboverview.aspx
2. Download inquisit Lab 5 (free 30 day trial) for your respective computer operating system 
3. After installation, ensure the program was downloaded and set up in the Applications directory of the computer


## Setting up Script directory with grader, task scripts, and output directories for participant data 
1. under the master branch of this repository (https://github.com/daelsaid/vmreact) download all the scripts by pressing the button at the top right- download and zip. 
2. This will likely be in your downloads folder
3. Move the zipped file to your desktop and unzip it. 

## VMREACT folder
1. In this folder you will see several directo open up the inquisit workflow script in the main folder (vmreaact_local_lab_main_workflow.sh) and change the two following variables

inquisit_dir=/Users/[their computer name]/Desktop/

grader_script= /Users/[their computer name]/Desktop/

TO RUN:
1. open terminal
2. drag full_inquisit_wkflw_all_sites.sh  into a terminal window (enter the appropriate arguments as noted in the readme and usage function).
3. Task runs, reorganizes data, converts to CSV/readable format and scores everything. 