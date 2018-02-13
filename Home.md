## Biocore Package Downloads Repos

A repository to create automations that download and Install external bioinformatics packages.
For each installed package, this tool can be setup to run an automation that checks if a new version
of the tool is release. As soon as it detects a new release of the tool, the automation will
download and install it locally.


## What It Does

For each package installed,the automation creates a root directory 
that is the name of the tool in the path set in the main Configuration (EXTERNAL_SOFTWARE_BASE).

Under the tool root directory, you will find:
1. A file (current_release_NUMBER) that stores the latest version of this tool
2. A directory for each version of this tool installed
3. A symbolic with this tool name that points to the latest version installed 

## Repos Organization 
Each tool is a sub-directory that contains:
1. the tool configuration file
2. the tool dependencies file
3. the tool install script

In addition to tool directories, the following are found under the package's root.
* Configuration.default
* Install
* cloneGitRepos.sh
* download_package
* getCurrentReleaseNumber.sh
* runDownloadGitRepos.sh
* runDownloadPackage.sh

### Getting Started
* [[Installing this package|Installing-This-Package]]
* [[Bioinformatics packages Included | Bioinformatics-packages-Included]]
* [[Creating A Package's Download/Install Automation  | Creating-Package-Install-Automation]]

### Dependencies 
1. git (tested with version 1.8.3.1)
2. sh
3. wget (tested with GNU Wget 1.14 built on linux-gnu)