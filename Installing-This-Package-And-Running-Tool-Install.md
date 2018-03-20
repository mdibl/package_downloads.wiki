## How To Install This Package

Very simple:

1) Clone (or export) this repos
2) Cd to the repos directory and run the setup.sh script 
3) Update the "Configuration" file
   - Set SOFTWARE_BASE   --- Where to create global bin/,lib, include/
   - Set EXTERNAL_SOFTWARE_BASE -- Where to install Packages
   - Set PACKAGE_DOWNLOADS_BASE -- Absolute Path to this package
   - Set LOGS_BASE    -- Absolute path to where logs will be created

And voila!

## How To Start Tool Installs

Very simple:

1) Make sure you've ran the setup script and updated the "Configuration" with the correct path
2) Run ./getToolVersion.sh tool_name - to fetch the current version of the tool
    **OR** Run ./getToolVersion.sh tool_name version -- to specify the version to install

  **Note:** 
 ```
  The version of the tool to install is stored 
  in EXTERNAL_SOFTWARE_BASE/tool_name/current_release_NUMBER file
```

3) Run ./runGetPackage.sh tool_name  - to install the version of the tool set in the current_release file

And Voila!