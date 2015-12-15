First setup a new uboonecode environment. Download the uboonecode source (mrb g uboonecode), build and install (mrb i).

The fhcl file that sets the GDML file used is in srcs/uboonecode/uboone/Geometry/geometry_microboone.fcl

You'll need to change the following:

    microboone_geo:
    {
         SurfaceY:        6.9e2                           #in cm, vertical distance to the surface                                                                                                                 
         Name:            "microboonev8"
         GDML:            "microboonev8.gdml"
         ROOT:            "microboonev8.gdml"
         DisableWiresInG4: true                           # Whether to use wirefree geometry in LArG4                                                                                                              
                                                          #  As per Brians request, wire free file is specified by                                                                                                 
                                                          #  [GDMLFileName]_nowires.gdml                                                                                                                           
    }

