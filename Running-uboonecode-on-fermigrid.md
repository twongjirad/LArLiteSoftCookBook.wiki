# Running uboonecode/larsoft on fermigrid

These steps are primarily for MicroBooNE. 

## Preamble

### pre-reqs
These instructions assume you have checked out a copy of uboonecode. (Click [here](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment) to read about how to perform this first step.) If changes were made, we also assume you have successfully been able to compile the code.  Also, remember to have run `mrb i -j4` to properly install the code into the `localProducts` folder of your custom build.  The binaries in this `localProducts` folder is what will be packaged up, sent to the worker nodes, and run.  

### submission tool: project.py
We use a tool called `project.py` which manages the submission of the jobs and the subsequent tracking of a job's success. It is a python script which operates with the `jobsub` tool, which is Fermilab's interface tool to condor -- which is the job submission system used by Fermigrid.

### project xml
`project.py` is configured using a project xml file. We have to give the xml file information you might expect:

* the location of the code to run (our packaged up `localProducts` folder)
* the location of the output
* the input file lists (there are a couple of ways to define this)
* meta data for controlling job behavior and node requirements

### input data

For the input list, you have basically two choices:
* a text file containing the full paths of the files
* the more common choice: a filelist defined by a "`samweb` definition"
samweb is a database tool to register/track files stored on the `/pnfs` network drive system. As a network drive system (and a heavily used one at that -- it is servicing all Fermilab experiments as far as I know), you have to be a little careful about 

### tip to avoid relatively frequent error
Note: sometimes you'll see jobs end very early.  There are many reasons for this and you'll have to grab the job logs to figure out what happened (more on this below). But one relatively common problem is that something is messed up in the localProducts build.  One tip is to blow up the build and compile/install from scratch.  To do this:

    $> mrb z
    $> cd [to the localProducts folder]
    $> rm -r *
    $> mrbsetenv
    $> mrb i -j4

The first command deletes the build folder. The second/third command destroys the exisiting binaries in the `localProducts` folder.

## Steps in brief

* re-setup your uboonecode environment (if not already setup). test: does `which lar` find a binary?
* tar up your `localProducts` directory. From your uboonecode's top directory (to go there use: `cd $MRB_TOP`) 

      make_tar_uboone.sh larsoft.tar

  Note that `larsoft.tar` can be anything you want.
* make a work directory. Often, I will make a directory in `/uboone/app/users/[username]/`
* in the work directory, we need to setup a project.py 


