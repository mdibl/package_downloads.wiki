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

## How To Start Tool Installs
Make sure you've ran the setup script and updated the "Configuration" with the correct path.
Then repos directory and:

1) Update the  EXTERNAL_SOFTWARE_BASE/tool_name/current_release_NUMBER file 
 ```
  Either by: 
      Running  ./getToolVersion.sh <tool_name> - to fetch the current version of the tool
      or 
      Running  ./setToolVersion.sh <tool_name> <version> -- to specify the version to install
 ```
2) Run ./runGetPackage.sh tool_name  - to install the version of the tool set in the current_release file

And Voila!