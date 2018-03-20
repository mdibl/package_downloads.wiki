This script is called by the main install script (install_package.sh) 
for the install of packages we only download binaries.

What it does:

- source the main config file to set global path
- source the dependencies config file 
- make sure files are installed where expected - get rid of temp dir
- Where applicable:
```
  a. Copy executables to /opt/software/bin
  b. Copy includes to /opt/software/include
  c. Copy libs to /opt/software/lib[64]
```

## Packages

1. [[blat | Blat ]]
2. [[cufflinks | Cufflinks]]
3. [[eigen | Eigen Libraries]]
4. [[fastqc | Fastqc]]
5. [[jenkins | Jenkins]]
6. [[kallisto | Kallisto]]
7. [[salmon | Salmon]]
8. [[samtools | Sammtools]]
9. [[stringtie | Stringtie]]
10. [[tophat | Tophat]]
11. [[trimgalore |Trimgalore]]
12. [[timmomatic | Trimmomatic ]]