1) Check https://github.com/mdibl/package_downloads/wiki/Bioinformatics-packages-Included and see which
of the types listed under "Package Types" best aligns with the new tool and select one of the tools under that
category as template

2) Cd to the package base
3) cp -R template_tool new_tool
   where ***template_tool*** is the name of the tool you selected to
   use as template and ***new_tool** is the name of the new tool all in lowercase
4) cd new_tool 
    a) rename and edit the *_dependencies.cfg file
    b) rename and edit the *_package.cfg file 
    c) edit the install script if applicable 