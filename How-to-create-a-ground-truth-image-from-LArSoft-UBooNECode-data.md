## Quick Summary on how to do this

* First, create a Supera process module. Use one of the existing ones as a template -- but, basically, one is gathering truth larsoft data products and passing it to a function to create your ground truth labels
* The Supera header also includes lines to create a factory instance for your module, so that the maanger module, `LArSoftSuperaSriver` can call it up and run it
* The `LArSoftSuperaSriver` is configured using a supera fcl file, which allows you to run a series of supera modules.  The modules can reference the produces of upstream supera models in case that is helpful in generatingn your ground truth.

* after your write your module, you need to setup the fcl files to run it
* to do so using a template soluation, add a configuration for it in dlprod_fclbase_analyzer.fcl by creating a copy of SuperaWholeView and then set the configuration super fcl.
* add the configuration to the set of dl analyzers: `dlprod_analyzers`
* then you can call this analyzer in your driver fcl file
* tutorial slides are needed here I think.

# Tutorial

## Pre-notes

This work will be done on the Fermilab machines, so you will need an account there.

The goal of this tutorial is to walk you through the task of generating truth information in the form of a labeled image.  The task will be to provide labels that provide us a way of determining distinct particles in an image. This is a specific task so that the tutorial can be concrete.  Of course, your truth labels and task will almost certainly be different.

Truth information includes (but is not limited to) the following: 1) pixel-wise labels in an image, 2) a list of labels fora whole image and 3) bounding boxes indicating the location of an object in an image.  The LArCV framework provides a means of storing all three types of truth information within a ROOT file.  It can, of course, storing images -- be it images of truth labels or an image of the TPC data.  It does so with the `Image2D` class.  LArCV also allows one to store a set of labels and bounding boxes using the `ROI` class. Each `ROI` instance can store a bounding box, i.e. (x,y) position along with height and width AND a label.  You can choose to use it store one type of information or another or both.  

For example, if you want to label an entire image as either neutrino or cosmic, you would save an ROI object with either a neutrino or cosmic label for each image. You would then leave the bounding box info unused.  However, if you wanted to save the bounding box positions of individual particles coming from a neutrino interaction, you would save the box information and particle ID of each particle using an `ROI` instance for each particle.

The task described in this tutorial will be on how to fill an image with truth information.

## Setup your larsoft environment

When starting out, you will need to get a copy of larsoft that contains the image conversion tools required and then build that code.  You will then modify this copy and rebuild when you implement your specific code for generating your ground truth image.

When coming back to the task, you do not need to re-download the code. But each time you log into the Fermilab machines, you will need to setup your code's environment variables again.

The general description for both of these tasks is given here:

Note that we have to checkout a specific branch of the code for two pieces of the uboonecode/larsoft software stack
* uboonecode: branch DL_br
* lardataobj: branch xxxx

## Create the files we need for our truth to image conversion



