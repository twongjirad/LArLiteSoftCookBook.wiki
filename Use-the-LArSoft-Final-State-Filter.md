The block from LAREVT filters.fcl

```
microboone_finalstateselectfilter:
{
 isVerbose: false
 module_type: "FinalStateSelectFilter"
 GenieModuleLabel: "generator"
        #Return an inclusive final state                                                                                                                                                                    
 isInclusive: true
        # List of particles to search for                                                                                                                                                                   
 PDG: [ 13, -13, 11, -11, 2212, 22] #NC 1 photon                                                                                                                                                            
        # Will return events with this many of above particles                                                                                                                                              
 PDGCount: [0, 0, 0, 0, 1, 1]
        # Will return events with only the specified number                                                                                                                                                 
 PDGCountExclusivity: [true, true, true, true, false, true]
 ######                                                                                                                                                                                                     
 # Commentary by Joseph                                                                                                                                                                                     
 #                                                                                                                                                                                                          
 # This example allows for no charged leptons                                                                                                                                                               
 # more than 1 proton and exactly 1 photon                                                                                                                                                                  
 #                                                                                                                                                                                                          
 ######                                                                                                                                                                                                     
}
```

## DL Code-base specific info

It is packed in the parameter block as

```
dlmc_filters: {
    swtrigger: @local::microboone_swtrigger_mc_bnb
    finalstatefilter: @local::microboone_finalstateselectfilter
    dlpmtprecuts: @local::microboone_dlpmtprecuts
}
```

in the file `dlmc_fclbase_producers.fcl` located in the `uboonecode/fcl/deeplearn` folder of uboonecode.



