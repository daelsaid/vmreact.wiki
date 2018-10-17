## Setting up the VMREACT package

#general repository download and setup
1. Under the main [master repository](https://github.com/daelsaid/vmreact) click the green button **"clone or download".**  
2. Click **Download Zip**-- this will likely save in your downloads folder.
3. Move the downloaded repository to your **desktop** and unzip the package.

## **VMREACT folder**
1. Rename downloaded folder to vmreact
2. open up a terminal window and type the following:

``cd ${HOME}/desktop/vmreact``

## **TO RUN**:
1. To run the local lab workflow, run the script: **vmreact_local_lab_main_workflow_all_sites.sh** by entering this into the already open terminal window:

`bash vmmreact_local_lab_main_workflow_all_sites.sh`  <`subject number` <`timepoint` <`site of administration` `list_type`

* subject number, 4 digits only: 1111
* timepoint: 1 or 2   
* site of administration: emoryu, newmex, default is stanford
* list_type:  
> Timepoint 1: leave blank  
Timepoint 2: 1, 2, 3, or 4  
requires knowledge of tp1 list given

2. After pressing enter, the may take a few seconds to load, but will being shortly thereafter
