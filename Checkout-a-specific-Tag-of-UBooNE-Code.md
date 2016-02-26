Sometimes you want work on a specific tagged version of uboonecode, not the latest and greatest.

First setup the uboonecode code environment you want following [this](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment)

After checking out the uboonecode source, go into the uboonecode folder (in srcs/uboonecode) and type

    git checkout -b myworkingbranch [the tag you want to use]


The reason we need to do this is that when you first checkout the uboonecode source (using mrb g) you are automatically placed at the head of develop.  If you setup out a fairly old version (using setup uboonecode <version>; mrb newDev), the uboonecode source will probably be out of sync with the rest of the LArSoft products.