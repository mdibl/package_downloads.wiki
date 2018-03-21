Each tool has a package config file that sets environment 
variables specific to the tool. Only few are required for each tool.

# Required
- **SHORT_NAME** : ``` The name of the tool - all in lowercase - This is used to create
               the tool base directories 
               ```
- **REMOTE_URL**: ```Url path to files on remote server ```
- **REPOS_TAG_PATTERN**: ```Used by getToolVersion.sh script to detect the release version format ```
- **REMOTE_VERSION_FILE**:```Used by getToolVersion.sh script to fetch the tool's current version```
- **RELEASE_DIR**: ```The Pattern/Format of the local directory for each release ```

## And 
### For Tools We Install From Binaries 
```
Set 
- REMOTE_FILES  
- EXPORT_GIT=false 
- TEMP_DOWNLOAD_DIR

If We Get The version info from a file, also set 
- VERSION_PREFIX
- VERSION_SUFFIX
- EXP_PREFIX

If We Get The version info from GitHub, also set 
- GIT_ORG
- GIT_REPOS
- CLONE_GIT=true
```
### For Tools We Install From Source
```
If we export the repos from GitHub, then set
- EXPORT_GIT=true

If we do a file download, then set  
- REMOTE_FILES  
- EXPORT_GIT=false 
- TEMP_DOWNLOAD_DIR

If We Get The version info from a file, also set 
- VERSION_PREFIX
- VERSION_SUFFIX
- EXP_PREFIX

If We Get The version info from GitHub, also set 
- GIT_ORG
- GIT_REPOS
- CLONE_GIT=true
```

## Tool's Information variables 

- SHORT_NAME=bamtools
- NAME="BamTools"
- LANGUAGES="C++"
- SRC_CONTROL=git
- DESC=

## Git Repos Info

- GIT_ORG=pezmaster31
- GIT_REPOS=${SHORT_NAME}
- REPOS_TAG_PATTERN="^v[0-9]+\.[0-9]+\.[0-9]+$"

## File Downloads Info

- REMOTE_DIR=${GIT_REPOS}
- REMOTE_SITE=${GIT_CLONE_URL_BASE}/${REMOTE_DIR}
- REMOTE_URL=${REMOTE_SITE}${REMOTE_DIR}
- REMOTE_FILES="R-latest.tar.gz"
```
 REMOTE_SITE and REMOTE_URL are the path to files remotely.
 REMOTE_URL is used to download REMOTE_FILES, and
 REMOTE_VERSION_FILE for packages we install from binaries,
or to clone/export git repos for packages we install from source.

```
- REMOTE_VERSION_FILE=${REMOTE_SITE}/${GIT_REPOS}.git
- VERSION_PREFIX='Release:'
- VERSION_SUFFIX=''
- EXP_PREFIX="head "
```
VERSION_PREFIX, VERSION_SUFFIX,  EXP_PREFIX are used
 to detect and parse the release expression in the REMOTE_VERSION_FILE
 using regular expression match
```
- untar_flag=true
- untar_prog="tar -xvzf"
- untar_dir=""
- local_untar_dir=""

## Local Install Info 

- RELEASE_DIR=$GIT_REPOS-${RELEASE_NUMBER}
- EXPORT_GIT=true
- CLONE_GIT=true
- TEMP_DOWNLOAD_DIR=${RELEASE_DIR}

## Wget Options
- remote_user=anonymous
- remote_password=biocore@mdibl.org
- WGET_OPTIONS=" --user=$remote_user --password=$remote_password --no-parent -S -t 10 -nd -m"