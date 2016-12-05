### the answer

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    ups list -aK+ uboonecode
    setup uboonecode v05_08_00 -q e9:prof
    mkdir myubcode
    cd myubcode
    mrb newDev
    source localProducts_larsoft_v05_08_00_e9_prof/setup
    cd srcs
    mrb g uboonecode -t v05_08_00
    mrbsetenv
    cd .. (or from anywhere)
    mrb i


### annotated

setup the UPS system

    source /grid/fermiapp/products/uboone/setup_uboone.sh

print out a list of uboonecode versions

    ups list -aK+ uboonecode

setup the version you desire.  for this example using "v05_08_00" with qualifier "e9:prof". The version updates a lot.

    setup uboonecode v05_08_00 -q e9:prof

make a new directory for your copy of uboonecode

    mkdir myubcode
    cd myubcode

make a new mrb environment

    mrb newDev

setup the environment for the code. note that the * is not part of the command.

    source localProducts[...]/setup

checkout some code.  (Note that if you are only running programs and note developing) you can skip this and the next step.)

    cd srcs
    mrb g uboonecode  -t v05_08_00 (and/or larcore, lardata, larsim, etc.)

setup the environment

    mrbsetenv

build (and install) the checkout code (or the code you've modified). You can determine the number of cores used to build the code after -j.

    mrb i -j 4

Get coffee.

Next time to reload this environment

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    cd myubcode
    source localProducts*/setup
    mrbsetenv


Note, that by default, when you check out a new copy of uboonecode (the 'mrb g' command above), you are placed on the develop branch.   If you want to checkout a specific tagged version of uboonecode, then checkout this [page](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Checkout-a-specific-Tag-of-UBooNE-Code).
    