# Preparing Images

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

Here, the version we will need to setup is v06_37_00. We also make note of the qualify e14. We will use this version and qualifier for what follows, but these tags can change.

Using the version and qualifier, follow [these instructions](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment). We summarize them here. Replace `djt45` with your username.

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    cd /uboone/app/users/djt45
    mkdir develop_dl
    cd develop_dl
    setup uboonecode v06_37_00 -q e14:prof
    mrb newDev
    source localProducts_larsoft_v06_37_00_e14_prof/setup
    cd srcs
    mrb g uboonecode
    cd uboonecode
    git checkout develop_dl
    mrbsetenv
    mrb i -j4


To re-setup a new shell to use this code

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    cd /uboone/app/users/djt45/develop_dl/
    source localProducts_larsoft_v06_37_00_e14_prof/setup
    mrbsetenv



### 