Each tool has a package config file that sets environment 
variables specific to the tool.

## Tool's Information variables 

- SHORT_NAME=bamtools
- NAME="BamTools"
- LANGUAGES="C++"
- SRC_CONTROL=git
- DESC=

## Git Repos Info

- GIT_ORG=pezmaster31
- GIT_REPOS=${SHORT_NAME}

## File Downloads Info

- REMOTE_SITE=${GIT_CLONE_URL_BASE}/${GIT_ORG}
- REMOTE_DIR=${GIT_REPOS}
- REPOS_TAG_PATTERN="^v[0-9]+\.[0-9]+\.[0-9]+$"
- REMOTE_VERSION_FILE=${REMOTE_SITE}/${GIT_REPOS}.git
- REMOTE_URL=${REMOTE_SITE}${REMOTE_DIR}
- REMOTE_FILES="R-latest.tar.gz"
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