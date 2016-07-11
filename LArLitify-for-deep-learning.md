This is a special case for lartifying.  Some first calibration adjustments are made to the wires. We also produce specific data products.

The fcl files to do this are on a special branch.  So first, one needs to setup a uboonecode environment and checkout branch (as of the time of this writing)
 
     origin/v05_08_00_01_dl_v00

one can do this (after setting up and checking out uboonecode)

     git checkout -b [username]_v05_08_00_01_dl_v00 origin/v05_08_00_01_dl_v00


Then setup this code to be able to [larlitify](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/LArLitify:-Running-LiteMaker)

Then use the fcl files in uboonecode/fcl/deeplearn

For example,

     lar -c data_to_larlite.fcl -s [source larsoft file]
 
## Running on the grid

[See this.](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/LArLite-on-the-Grid)