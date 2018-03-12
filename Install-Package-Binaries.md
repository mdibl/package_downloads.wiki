This script is called by the main install script (install_package.sh) 
for the install of packages we only download binaries.

What it does:

- source the main config file to set global path
- source the dependencies config file 
- Where applicable:
```
  a. executables to /opt/software/bin
  b. includes to /opt/software/include
  c. libs to /opt/software/lib[64]
```