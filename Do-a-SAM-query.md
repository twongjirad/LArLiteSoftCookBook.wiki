## The Answers

(Note, you need to setup these tools. The quickest way is to [setup](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment) a uboonecode environment. SAM tools are setup.)

* Look up date ranges

    samweb list-files "start_time> '2015-10-29T22:53:40-05:00' and start_time < '2015-10-29T22:54:40-05:00'"

* Look up ran number X

    samweb list-files "run_number X"

*  Of course the file lists don't show up in order. If this bothers you

    samweb list-files "run_number X" | sort

## Website to create/edit data definitions

[Defintion Editor] (http://samweb.fnal.gov:8480/sam/uboone/definition_editor/)

Tips:

Pick out raw binary only: 

    file_format = binaryraw-uncompressed

Merged EXT+BNB events (swizzled):

    ub_project.stage=mergeext_bnb

Merged BNB events (swizzeld):

    ub_project.stage=mergebnb

Reco1 files:

    ub_project.stage=reco1

## How to make a file list with file locations (for use in project.py)

(note we will use files for run 3170 as an example)

* First list the files:  samweb list-file "run_number 3170"
* Then pick one file at random and get it's location: samweb locate-file "PhysicsRun-2015_10_4_10_7_54-0003170-00312.ubdaq"
* Now make a sorted file list with the folder

        samweb list-files "run_number 3170" | sort | awk '{print "/pnfs/uboone/data/uboone/raw/online/assembler/v6_00_00/00/00/31/70/"$0}' > filelist_run3170.txt

## Reference

https://cdcvs.fnal.gov/redmine/projects/sam/wiki/User_Guide_for_SAM