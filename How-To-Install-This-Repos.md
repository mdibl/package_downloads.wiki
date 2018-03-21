## How To Install This Package

Very simple:

1) Clone (or export) this repos
```
   cmd: git clone https://github.com/mdibl/package_downloads.git 
```
2) Cd to the repos directory and run the setup.sh script 
```
   a. cd package_downloads
   b. run ./setup.sh 
   
```
3) Update the "Configuration" file (package_downloads/Configuration ) 
   - Set SOFTWARE_BASE   --- Where to create global bin/,lib, include/
   - Set EXTERNAL_SOFTWARE_BASE -- Where to install Packages
   - Set PACKAGE_DOWNLOADS_BASE -- Absolute Path to this package
   - Set LOGS_BASE    -- Absolute path to where logs will be created

And voila!

## How To Start Tool Installs Automation 
Make sure you've ran the setup script and updated the "Configuration" with the correct path.
Then cd to the repos directory and:

1) Get or Set The version of the tool to download
 ```
  Either by: 
      Running  ./getToolVersion.sh <tool_name> - to fetch the current version
      or 
      Running  ./setToolVersion.sh <tool_name> <version> - to specify the version

  Example:
    To get the current version of bamtools, run: ./getToolVersion.sh bamtools
    To specify that bamtools version v2.5.1 be installed,
       run : ./setToolVersion.sh bamtools v2.5.1

Running either one of the scripts will update 
the EXTERNAL_SOFTWARE_BASE/tool_name/current_release_NUMBER file.

The file current_release_NUMBER is used by runGetPackage.sh 
to install the specified version of the tool .

 ```
2) Install The Tool of interest 
```
 Run ./runGetPackage.sh tool_name  - to install the version 
    of the tool set in the current_release file

Example:
  ./runGetPackage.sh bamtools

This will install bamtools-v2.5.1 under EXTERNAL_SOFTWARE_BASE/bamtools
then copies bin, includes, and lib files under SOFTWARE_BASE/bin,
SOFTWARE_BASE/includes, SOFTWARE_BASE/lib64, SOFTWARE_BASE/lib as needed.

```

And Voila!