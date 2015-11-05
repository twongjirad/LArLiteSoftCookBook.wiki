## The Answers

(Note, you need to setup these tools. The quickest way is to [setup](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment) a uboonecode environment. SAM tools are setup.)

* Look up date ranges

    samweb list-files "start_time> '2015-10-29T22:53:40-05:00' and start_time < '2015-10-29T22:54:40-05:00'"

* Look up ran number X

    samweb list-file "run_number X"

*  Of course the file lists don't show up in order. If this bothers you

    samweb list-file "run_number X" | sort

## Website to create/edit data definitions

[Defintion Editor] (http://samweb.fnal.gov:8480/sam/uboone/definition_editor/)

Note the run number button doesn't work (of course).

## Reference

https://cdcvs.fnal.gov/redmine/projects/sam/wiki/User_Guide_for_SAM