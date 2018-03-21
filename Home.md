## Biocore Package Downloads Repos

A repository to create automations that download and Install external bioinformatics packages.
For each installed package, this tool can be setup to run an automation that checks if a new version
of the tool is available. As soon as it detects a new release of the tool, the automation will
download and install it locally.


## What It Does

For each package installed,the automation creates a root directory 
that is the name of the tool in the path set in the main Configuration (EXTERNAL_SOFTWARE_BASE).

Under each installed tool root directory, you will find:
1. A file (current_release_NUMBER) that stores the latest version of this tool.  
   this file is updated by getToolVersion.sh script
2. A directory for each version of this tool installed
3. A symbolic with this tool name that points to the latest version installed 

## Usage
see: [[Installing this package And Running Tool Install| Installing-This-Package-And-Running-Tool-Install]]

## Dependencies 
1. git (tested with version 1.8.3.1)
2. sh
3. wget (tested with GNU Wget 1.14 built on linux-gnu)
4. make
5. cmake
6. tar
7. locate
8. pip
9. virtualenv
10. unzip

## Repos Organization 
### Tools 

Each tool is a sub-directory that contains:
1. [[a configuration file | Tool-Specific-Config]]
2. [[a dependencies file | Tool-Specific-Dependencies]]
3. [[an install script (only for some tools) | Tool-Specific-Install-Script]]

The name of each tool is all in lowercase and matches the name of the install root directory of the tool.
Different versions of each tools are installed under the same root directory and the name of
the root directory is the same as the tool's name.

### Main Scripts and Config 

In addition to tool directories, the following are found under the package's root.
* [[Configuration.default | Package-Main-Configuration ]]
* [[setup.sh | Setup-Script]]
* [[getToolVersion.sh | Get-Tool-Version-Script]]
* [[gitExportRepos.sh | Export-Git-Repos-Script ]]
* [[download_package.sh | Download-Package-Script ]]
* [[install_package.sh | Install-Package-Main-Script ]]
* [[install_binaries.sh | Binaries-Installs-Script ]]
* [[check_package_install.sh | Check-Install-Script]]
* [[runPackageInstall.sh | Package-Install-Main-Script]]
* [[setToolVersion.sh | Set-Tool-Version-Script]]

## Getting Started
* [[Installing this package And Running Tool Install| Installing-This-Package-And-Running-Tool-Install]]
* [[Tools We Install From Binaries | Tools-We-Install-From-Binaries]]
* [[Tools We Install From Source | Tools-We-Install-From-Source]]
* [[Bioinformatics packages Included | Bioinformatics-packages-Included]]
* [[Creating A Package's Download/Install Automation  | Creating-Package-Install-Automation]]