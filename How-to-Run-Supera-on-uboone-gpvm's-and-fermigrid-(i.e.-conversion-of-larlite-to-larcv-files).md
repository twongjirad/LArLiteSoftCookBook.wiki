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



