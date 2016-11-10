# How to run LArCV's Supera on GPVMs

Supera is the name of the program in LArCV that converts larlite data into the LArCV file format used in DL training and analysis.

This assumes you have setup the DL branch of larsoft (either v5 or v6) and have already run litemaker to produce larlite files on the grid.  For more info on this, go [here](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/LArLitify-for-deep-learning).

The steps are a bit involved and are as follows:

  * make simlinks to the larlite files
  * setup a process ID file which maps the job process id to a set of larlite files
  * make a set of input filelists which provides the path to larlite files a job will run on
  * copy the input filelists to pnfs, so that they can be transferred to a worker node
  * modify a bash script that your worker nodes on the grid will run
  * setup your project.py file to run your bash script

Its a lot of steps, and basically, we've hijacked the `project.py` routine to run the executable, `supera`, that is not `lar`.

## Pre-reqs

First, make sure you've setup LArCV on the gpvms.  There are now versions of LArCV available on the gpvm's via UPS. As the time of this writing, the available versions are here:

    > ups list -aK+ larcv
    "larcv" "v00_01_00" "Linux64bit+2.6-2.12" "e9:prof" "" 
    "larcv" "v06_09_00" "Linux64bit+2.6-2.12" "e10:prof" "" 
    "larcv" "v05_09_00" "Linux64bit+2.6-2.12" "e9:prof" "" 

If you setup the DL branch of ubooneboone code, larcv should also be setup in the process. To test it, try

    > supera
    ***********************
    RUN SUPERA
    ***********************
    usage: supera [cfg file] [output file] [input 1] [input 2] [input 3] [input 4]

The following assumes you've set things up via the uboonecode DL branches:

     remotes/origin/v05_08_00_01_dl_v00
     remotes/origin/v06_11_00_dl_v01

## Make simlinks

In the fcl folder of the DL uboonecode branch, you'll find a python script `srcs/uboonecode/fcl/deeplearn/dl_production_v00/link_maker.py`.  The usage is:

    > python link_maker.py
    usage: link_maker.py [xmlfile] [folder where simlinks should be made]
    special: if folder is simply kazu, links made at: '/uboone/data/users/kterao/dl_production_symlink_v00/%s' % UNIQUE_NAME

As the above says, provide the xml file you used to larlitify your larsoft files, and then provide a folder where simlinks to the output of your grid jobs should go.  Note: you should put that folder somewhere on PNFS (`/pnfs/uboone/scratch/users/` or `/pnfs/uboone/persistent/users/`).

After you run it, you should find in the output folder, simlinks with ordered by a number:

    