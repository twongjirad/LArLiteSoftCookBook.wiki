Running on the grid often involves debugging weird errors by deciphering cryptic error messages.  Here is a list of solved issues.

To get error messages, one should inpsect the logs of a job.  To get them type

    jobsub_fetchlog --jobid=11390277.0@fifebatch1.fnal.gov

where `11390277.0@fifebatch1.fnal.gov` is an example of a job id.  You'll get a tar file which you can unpack (`tar -zxvf [].tgz`). You'll see something like this


    larlite-mcc7_cosmic_extbnb_detsim_to_larlite-v05_08_00.sh
    larlite-mcc7_cosmic_extbnb_detsim_to_larlite-v05_08_00.sh_20161030_100952_1555257_0_1_.cmd
    larlite-mcc7_cosmic_extbnb_detsim_to_larlite-v05_08_00.sh_20161030_100952_1555257_0_1_wrap.sh
    larlite-mcc7_cosmic_extbnb_detsim_to_larlite-v05_08_00.sh_20161030_100952_1555257_0_1_.log
    larlite-mcc7_cosmic_extbnb_detsim_to_larlite-v05_08_00.sh_20161030_100952_1555257_0_1_cluster.11390277.0.out
    larlite-mcc7_cosmic_extbnb_detsim_to_larlite-v05_08_00.sh_20161030_100952_1555257_0_1_cluster.11390277.0.err


  * the `.cmd` file is the job file sent to condor
  * the first script is a script that launches the larsoft job (calls `lar`)
  * `_wrap.sh` is the script that condor is told to run, which eventually calls the larsoft script
  * `.log` is the condor log file
  * `.out` is the standard output from the job
  * `.err` is the standard error output from the job

# Trouble determining application name.

This message is found in the `.out` file.