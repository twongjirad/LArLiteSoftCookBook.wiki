# Making a Sample of Images

We describe the steps to make neutrino interaction pictures from the very beginning

### Setup `develop_dl` branch of UBooNE Code

First, determine the tagged version of uboonecode required.

Go the redmine repository browser [here](https://cdcvs.fnal.gov/redmine/projects/uboonecode/repository/changes/ups/product_deps?rev=develop_dl)

Click on the view tab.  In the source, find the version of ubooncode

    # This @product_deps@ file defines dependencies for this package. 
    # The *parent* line must the first non-commented line and defines this product and version	
    # The version must be of the form vxx_yy_zz (e.g. v01_02_03)	
    parent uboonecode v06_37_00	
    defaultqual e14	

Here, the version we will need to setup is v06_37_00. We also make note of the qualify e14. We will use this version and qualifer for what follows, but these tags can change.	




