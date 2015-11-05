### the answer

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    ups list -aK+ uboonecode
    setup uboonecode v04_29_00 -q e9:prof
    mkdir myubcode
    cd myubcode
    mrb newDev
    source source localProducts_larsoft_v04_29_00_e9_prof/setup
    cd srcs
    mrb g uboonecode
    mrbsetenv
    cd .. (or from anywhere)
    mrb i


### annotated

setup the UPS system

    source /grid/fermiapp/products/uboone/setup_uboone.sh

print out a list of uboonecode versions

    ups list -aK+ uboonecode

setup the version you desire.  for this example using "v04_29_00" with qualifier "e9:prof". The version updates a lot.

    setup uboonecode v04_29_00 -q e9:prof

make a new directory for your copy of uboonecode

    mkdir myubcode
    cd myubcode

make a new mrb environment

    mrb newDev

setup the environment for the code. note that the * is not part of the command.

    source localProducts[...]/setup

checkout some code.  (Note that if you are only running programs and note developing) you can skip this and the next step.)

    cd srcs
    mrb g uboonecode (and/or larcore, lardata, larsim, etc.)

setup the environment

    mrbsetenv

build (and install) the checkout code (or the code you've modified)

    mrb i

Get coffee.

Next time to reload this environment

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    cd myubcode
    source localProducts*/setup
    mrbsetenv

### Quirks for v04_27_01

* in v04_29_00, the process is once again smooth so the following will be deleted in the future
    * had to change uboonecode/ups/product_deps. had to change parent uboonecode v04_28_00 to v04_27_01.  changed larsoft v04_28_00 to v04_27_01. changed ubutil v01_33_00 to v01_32_01.
    * I enabled uboonedaq_datatypes v6_15_03c_e9 using: setup uboonedaq_datatypes v6_15_03c_e9 -q e9:prof
* I enabled RawData/utils in uboonecode/uboone/CMakeLists.txt
* I enabled LiteMaker in uboonecode/uboone/CMakeLists.txt
* I enabled larlite so LiteMaker can link to it
* enabled fakebnb by merging in branch: git merge origin/feature/tmw_fakebnb (this has been fixed by Kazu) 
* had to comment out tpc header variable (unused) in the swizzler (probably fixed now)
    