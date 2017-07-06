# Running the Analysis Chain using the DLLEE Singularity Containers

These instructions are here to guide one through running any of the steps of the DLLEE Analysis Chain using Singularity containers. So far the systems that have Singularity setup to run is the Tufts cluster and the Mccaffrey workstation at Michigan.

These are the following steps

* Supera: convert LArSoft to LArCV/larlite formats
* Tagger
* SSNet
* Vertex
* Tagger Ana Metrics
* Vertex Ana Metrics

The goal is to have a set of events we will use for weekly integration tests. You are also free to use them to see how a change improves the analysis.  We plan to have the following ~1K+ samples available for development

* MC: BNB nue intrinsics with a 10 cm FV cut and a 1e1p final state cut
* MC: BNB mumu events with a 10 cm FV cut, a 10 cm containment for the muon endpoint, and a 1mu1p final state cut
* MC: corsika cosmic only events
* MC: BNB intrinsic nue only (i.e. no cosmics) using the same cuts as the above BNB nue intrinsics sample
* MC: NCpi0 sample
* MC: full BNB cocktail sample
* DATA: EXT-BNB events

## Making a container

In order to make a singularity container you will need a computer where you can run sudo commands in linux.  This will usually mean your laptop. For Mac OSX users, you probably have to install a VM, e.g. vagrant.

You can follow the installation instructions for Singularity [here](http://singularity.lbl.gov/docs-quick-start-installation).

Instructions for OS X [here](http://singularity.lbl.gov/install-mac).*WARNING* the instructions uses homebrew to install some dependencies.  If you use macports, do not install brew as well. This can cause your system to become unstable if you are not careful.

### DLLEE Unified container: for tagger, vertex, vertex analysis, tagger analysis stages

To make the container, first clone the repo containing the boostrap file (i.e. the file with instructions for Singularity on how to build the container). Then go into the folder.

    git clone https://github.com/twongjirad/singularity-dllee-ubuntu
    cd singularity-dllee-ubuntu

Make an empty image with an allocated space of 6 GB. The last argument is the name of the image. You can call it whatever you want.  

    singularity create --size 6000 singularity-dllee-unified-070417.img

Next, build the image using the bootstrap file

    sudo singularity bootstrap singularity-dllee-unified-070417.img Singularity

Now we have to go into the container and copy into it the MicroBooNE photon library data.  First, place the file in /tmp (make that folder on your computer or VM if you don't have it). If you don't have a copy of the library, just ask someone where you can get one.

    cp uboone_photon_library_v6_efield.root /tmp/

We copy the file to this location because when we load the image, this will folder will be mounted into the container.  So, now go into the container. You'll first get a prompt that looks like `Singularity>`. Type `bash` to start a bash shell.

    sudo singularity shell --writable singularity-dllee-unified-070417.img
    Singularity> bash

Now copy the photon library into the right place.

    cp /tmp/uboone_photon_library_v6_efield.root /usr/local/share/dllee_unified/larlite/UserDev/SelectionTool/OpT0Finder/PhotonLibrary/dat/

Finally, exit the container. You'll have to type `exit` twice.

That's it. Now transfer the container to either Tufts or Michigan.    

### SSNet container: for ssnet stage

Instructions later. Don't anticipate this changing much.

## SUPERA

Instructions for this is on the main page of this wiki.

## TAGGER

### On Tufts

Go to your home directory. It will look something like this

    /cluster/home/username

You can make a folder for the scripts, but anywhere underneath the home folder is required.

Clone the scripts repository for the tagger

    git clone https://github.com/twongjirad/dllee-tufts-slurm.git

Go into the folder. The first thing to do is to prepare the list of jobs to run.  To do so, go into `make_inputlists.py` and choose the sample. Edit the location of the `larcv` or `larlite` files if needed.

```
...
# MCC8.1 Samples                                                                                                                                                                                            
# --------------                                                                                                                                                                                            

# MCC8.1 nue+MC cosmic: Tufts                                                                                                                                                                               
#LARCV_SOURCE="/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8.1/nue_1eNpfiltered/supera"                                                                                                      
#LARLITE_SOURCE="/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8.1/nue_1eNpfiltered/larlite"                                                                                                   

# MCC8.1 nue+MC cosmics: mccaffrey                                                                                                                                                                          
#LARCV_SOURCE="/home/taritree/larbys/data/mcc8.1/nue_1eNpfiltered/supera"                                                                                                                                   
#LARLITE_SOURCE="/home/taritree/larbys/data/mcc8.1/nue_1eNpfiltered/larlite"                                                                                                                                

# MCC8.1 nue-only: Tufts                                                                                                                                                                                    
#LARCV_SOURCE="/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8.1/nue_nocosmic_1eNpfiltered/supera"                                                                                             
#LARLITE_SOURCE="/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8.1/nue_nocosmic_1eNpfiltered/larlite"                                                                                          

# MCC8.1 numu+cosmic: Tufts                                                                                                                                                                                 
LARCV_SOURCE="/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8.1/numu_1muNpfiltered/supera"
LARLITE_SOURCE="/cluster/kappa/90-days-archive/wongjiradlab/larbys/data/mcc8.1/numu_1muNpfiltered/larlite"

# MCC8.1 NCpi0: Tufts                                                                                                                                                                                       
# NOT MADE YET                                                                                                                                                                                              

# MCC8.1 Cocktail: Tufts                                                                                                                                                                                    
# NOT MADE YET  
...        
```
    

### On McCaffrey

## SSNET

### On Tufts

### On McCaffrey

## Vertex

### On Tufts

### On McCaffrey

## Tagger Analysis Metrics

## Vertex Efficiency Metrics

