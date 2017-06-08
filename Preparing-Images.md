# Preparing Images

We describe the steps to make neutrino interaction pictures from the very beginning. To keep things focused, this tutorial will cover how to make MC neutrino + EXT-unbiased overlay events.

We will first make 8 events, using test files.  One should run the chain and confirm through the LArCV event display that things are working.

Once the images look good, we'll run a grid job capable of producing order of 10k events we need.

### Notes

* replace occurrences of my username, `tmw`, with your FNAL username

## Setup `develop_dl` branch of UBooNE Code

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
    cd /uboone/app/users/tmw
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
    cd /uboone/app/users/tmw/develop_dl/
    source localProducts_larsoft_v06_37_00_e14_prof/setup
    mrbsetenv



## Selecting a fcl file to use

The choice of file depends on one's aim. Most are located in

    /uboone/app/users/tmw/develop_dl/srcs/uboonecode/fcl/deeplearn


We provide a table of the fcl files below for reference. 

However, we've prepared special fcl files for this tutorial.  These will be used to make the neutrino+cosmic overlays events 

* /uboone/app/users/tmw/develop_dl/srcs/uboonecode/uboonde/LArCVImageMaker/example_drivers/dldata_driver_larlite_supera.fcl
* /uboone/app/users/tmw/develop_dl/srcs/uboonecode/uboonde/LArCVImageMaker/example_drivers/dlmc_bnb_nu_larlite_supera.fcl

### Simulation `fcl` files

| fcl | sample | produces |
| --- | ------ | -------- |
| dlmc_bnb_nc_larlite.fcl | | |
| dlmc_bnb_nu_larlite.fcl | | |
| dlmc_bnb_nue_appearance_larlite.fcl | | |
| dlmc_bnb_nue_intrinsic_larlite.fcl | | |
| dlmc_mcc8_cosmic_larlite.fcl | | |
| dlmc_1e1p_larlite.fcl |  pseudo-1e1p events created by generating particles from a common vertex. | yes |
| dlmc_1e1p3d_larlite.fcl | pseudo-1e1p events created by generating particles from a common vertex. stores 3D voxel info. | yes |
| dlmc_1mu1p_larlite.fcl | | |
| dlmc_multip_muminus.fcl | | |
| dlmc_multipvtx_larlite.fcl | | |
| dlmc_singlep_X | | |

### Data processing `fcl` files

| fcl | sample |
| --- | ------ |
| dldata_fclbase_driver.fcl | processes data. makes larlite files |

### Brief Explanation of these files

Let's take `dldata_larlite_supera.fcl` as an example. [More to come]

## Testing on an example data file

It's often good to check that things are still working on a small sample before running a grid job.

### Process the cosmic data test file

Copy the example fcl files, those in `example_drivers`, to some working directory.  You can also run the program in the `example_drivers` folder. 

To run the cosmic, use the following command which will process an example larsot cosmic ray file

    lar -c dldata_larlite_supera.fcl -s /uboone/data/users/tmw/dl_test_files/testfile_mcc8_r6307_extunbiased.root

### Generate 8 neutrino interactions

Run

    lar -c dlmc_bnb_nu_larlite_supera.fcl -n 8


### Checking the files with the LArCV viewer

On your laptop, you should build the DL LEE code, if you haven't done so already. For instructions on this go [here]().

If you have, go to the `dllee_unified/LArCV` folder, and copy the `larcv_[data/mc]_[timestamp].root` files you made in the previous steps. To run the viewer type

    python mac/view_rgb.py [your_larcv_file.root]


Note, remember to run `configure.sh` in your `dllee_unified` folder to setup the proper environment variables in your shell.

Another note: you can run this viewer from any folder in your file system, just use the full path

    python $LARCV_BASEDIR/mac/view_rgb.py [your_larcv_file.root]


# Merge the cosmic and neutrino images

This also requires a copy of the `dllee_unified` repo.  Go to the LArCV, again. Then go to 

    production/v06

You can run the merger program by 


    python merger.py simple_merger.cfg [larcv_mc_file.root] [larcv_data_