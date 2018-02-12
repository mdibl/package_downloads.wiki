## Biocore Package Downloads Repos

A repository to create an automation to download external bioinformatics packages.

### Repos Organization 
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
* [[Tools Included | Tools-Included]]
* [[Creating Package Downloads workflow | Creating-Package-Downloads-workflow]]

### Dependencies 
1. git (tested with version 1.8.3.1)
2. sh
3. wget (tested with GNU Wget 1.14 built on linux-gnu)