This file contains global configs and should be modified after 
running the setup.sh script and before running any other script.

Make sure you have full permissions to create/delete on those base directories. 

## Package Environment Variables 
You only need to modify the following four global variables :
* **SOFTWARE_BASE**
```
The Path to global  bin, include, lib directories. This is where the bin, 
includes, and lib of each tool will be copied after the install. 
This base directory should be included in your environment PATH.

For example:
 SOFTWARE_BASE=/opt/software 

```

* **EXTERNAL_SOFTWARE_BASE**
```
This is the base directory of all the third-party tools install - 
A sub-directory for each installed tool will be found here. 
Example:
EXTERNAL_SOFTWARE_BASE=/opt/software/external

Then we will have -
- /opt/software/external/blat -- based directory for all blat versions installed
- /opt/software/external/hisat2 -- based directory for all hisat2 versions installed
....

```

* **LOGS_BASE**
```
LOGS_BASE=/data/logs
```
* **PACKAGE_DOWNLOADS_BASE**
```
PACKAGE_DOWNLOADS_BASE=/home/bioadmin/package_downloads
```

#
# ***** CHANGE - Ends *****
# 