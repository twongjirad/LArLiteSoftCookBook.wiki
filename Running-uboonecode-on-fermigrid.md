# Running uboonecode/larsoft on fermigrid

These steps are primarily for MicroBooNE. 

## Preamble/ramblings

### pre-reqs
These instructions assume you have checked out a copy of uboonecode. (Click [here](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment) to read about how to perform this first step.) If you have made changes to the uboonecode source that you want to run, we also assume you have successfully been able to compile the code.  Also, remember to have run `mrb i -j4` to properly install the code into the `localProducts` folder of your custom build.  The binaries in this `localProducts` folder is what will be packaged up, sent to the worker nodes, and run.  

### submission tool: project.py
We use a tool called `project.py` which manages the submission of the jobs and the subsequent tracking of a job's success. It is a python script which operates with the `jobsub` tool, which is Fermilab's interface tool to condor -- which is the job submission system used by Fermigrid.

### project xml
`project.py` is configured using a project xml file. We have to give the xml file information you might expect:

* the location of the code to run (our packaged up `localProducts` folder)
* the location of the output
* the input file lists (there are a couple of ways to define this)
* meta data for controlling job behavior and node requirements

### input data and network drives

For the input list, you have basically two choices:
* a text file containing the full paths of the files
* the more common choice: a filelist defined by a "`samweb` definition"
samweb is a database tool to register/track files stored on the `/pnfs` network drive system. As a network drive system (and a heavily used one at that -- it is servicing all Fermilab experiments as far as I know), you have to be a little careful about how it's used. 

One important feature of `/pnfs`, also known as "dcache", is that files can be stored on the Fermilab tape drive system. Many of MicroBooNE's official data and MC files are stored there.  This fact is, in principle, suppose to be transparent to the user. If you access a file that is on tape, the system will ask a robot to grab the tape the data is on, and then copy it to some location on `/pnfs`.  But it's important to be mindful of this situation, because if you try to access files on tape in a poor manner, you will cause a giant bottleneck to the entire system. (e.g. asking for many individual transfers.)

To avoid bottleneck issues when we are trying to process a fairly large data sample, we will chop up large dataset definition, request to "pre-stage" the files as a block to `/pnfs`, and then launch our jobs.

### output data and network drives
Note that `/pnfs` is basically the only folders you should access on the worker nodes other than the `/cvmfs` drives where the larsoft software packages can be accessed. In `/pnfs` there are two locations we can use
* `/pnfs/uboone/persistant/users`
* `/pnfs/uboone/scratch/users`
As the name suggests, `scratch` is a relatively temporary space. Files that have not been accessed for a couple of weeks will be deleted, leaving room for others to write to it. This is the place you should try to write your files if you know you only need them for a short time.  `persistant` is for more long term files. It is also a more limited resource, I believe.  One must try to avoid storing unneeded files on persistant as much as possible.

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

      $> make_tar_uboone.sh larsoft.tar

  Note that `larsoft.tar` can be anything you want.
* make a work directory. Often, I will make a directory in `/uboone/app/users/[username]/`
* in the work directory, we need to setup a project.py xml file
* either identify a dataset definition you want to use or create one. If the data set is large, chop it up such that about 1000 files are in each subset
* pre-stage the data set
    
      $> samweb prestage-dataset --defname=[dataset definition]

* launch the jobs

      $> project.py --xml [project xml] --stage [project stage] --submit

* wait. to check status of your jobs you can run:

      $> jobsub_q --user [username]

  (this is a good command to create an alias for. in my ~/.bash_profile I have 

      `alias qstat='jobsub_q --user [myusername]'`

* when jobs are done, update the project status using

      $> project.py --xml [project sml] --stage [project stage] --check[ana]

   the last argument is `check` if you are creating larsoft (art) files. It's `checkana` if you are making `larlite` or `larcv` files.
* if you have more jobs to submit in your dataset definition run

      $> project.p --xml [project xml] --stage [project stage] --makeup

* repeat this and the previous step until all the jobs are finished, or you are satisfied

## Detailed Explanations

### Uboonecode environment/setup tarball

We assume you've already have a copy of uboonecode, that it's built, and you have tested that your job runs fine. Make sure to test things first, so you don't waste time on the grid.

If you need files to test with check out:

      /uboone/data/users/tmw/dl_test_files

You'll find a number of different types of files, from MC to data, EXTBNB to BNB events.

If the code is OK, we must make a tarball of the `localProducts` folder. This will be shipped to the worker node, unpacked, setup, and the run. This is how you get your version to run, instead of using the tagged versions built and installed on `/cvmfs`. 

    $> cd $MRB_TOP
    $> make_tar_uboone.sh larsoft.tar

### project.py xml

An example (as of Dec 18) of a project.py xml can be found [here](https://github.com/twongjirad/LArLiteSoftCookBook/blob/master/examples/project.py/project_supera_mcc8.4cocktail_p00.xml).





