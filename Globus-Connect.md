
### globus connect tutorial (ubunutu)


**Create Globus account**
https://www.globus.org/SignUp
- for security reasons, do not use same username/password as your HPC account


**Generate SSH Key**
https://support.globus.org/entries/23690606
- generate ssh key if you do not already have one
- to check if you have an ssh key look in your ~/.ssh folder. you public key is called id_rsa.pub and your private key is call id_rsa
- do NOT share you private key with any application. only use your public key
- open id_rsa.pub and copy your public key to clipboard


**Add SSH Key to Globus Account**
https://support.globus.org/entries/20979751
- go to the "manage identities" page while logged into your account on the globus site
- click "add linked identity" then select "add ssh public key"
- paste your key into the text area and update the label if you want to (useful if you plan to add ssh keys from multiple computers to your globus account)


**Install Personal Endpoint on Your Computer**
- install via command line - https://support.globus.org/entries/24078973
- install via interface - https://support.globus.org/entries/23881557-Globus-Connect-Personal-for-Linux


**Setup Folder to Use with Globus**
- command line:
 - if you installed globuspersonalconnect in your home directory, open ~/.globusonline/lta/config-paths
 - each folder you want to accessible via globus should be its own line with the format ~/path/to/folder,0,1 (path,0,0 is for read only while path,0,1 allows writes)
- interface:
 - start globus connect personal
 - go to file>preferences and add the folder you want to use to the list (all folders listed are readable by globus but be sure to click the write checkbox if you want to be able to write files to your machine)


**Quick Launch Globus Personal Endpoint GUI (Ubuntu)**
- create a bash script named "globus.sh" in your home (~/) directory with the following code (assumes you install Globus Connect in a folder called "globus" in your home directory. Change path and version number if necessary.):
```
   #!/bin/bash
   ~/globus/globusconnectpersonal-2.1.3/globusconnectpersonal &
```
- type `bash ~/globus.sh` in your terminal to launch Globus Personal Endpoint GUI


**Transfer Files**
https://www.globus.org/researchers/getting-started
- while logged into your Globus account use the "quick links" menu in the top right to go to the transfer page
- on one side add the HPC endpoint (wmhpc#sciclone) and path (/sciclone/aiddata10)
- on the other side select your personal endpoint which will be in the form of <globus_username>#<endpoint_name> (do not include the <>) and add the local path you set up for your globus data (ie: /~/globus-data)
- select the data you want to transfer from one side then click the arrows to transfer it to the other side
- you can watch the transfer and get details by clicking on the transfer under the "Activity" header at the bottom of the page
- your computer may experience significant lag while the transfer is taking place


**references**
- running via command line - https://support.globus.org/entries/23868241
- main site - https://www.globus.org/globus-connect



