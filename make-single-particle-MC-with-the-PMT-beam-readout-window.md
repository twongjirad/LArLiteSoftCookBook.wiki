### the answer

checkout the scripts [here](https://github.com/twongjirad/LArLiteSoftCookBook/tree/master/examples/gensingleparticle_wbeamwin)

note that any single particle fcl file (in ubooncode/fcl/gen/single) will "probably" work

### annotation

by default, the PMT readout will only produce cosmic discriminator windows. This is because the event generator (larsim/EventGenerator/SingleGen_module.cc) does not make a sim::BeamGateInfo data product (larsim/Simulation/BeamGateInfo). This is used by ubooncecode/uboone/OpticalADCSim_module.cc to determine if a beam window readout is needed.

### references

that sounded like a lot of PMT readout gobbledegook? then, go [here](http://microboone-docdb.fnal.gov:8080/cgi-bin/ShowDocument?docid=2470) for some background info.