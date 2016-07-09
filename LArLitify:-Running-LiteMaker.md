The goal is to convert larsoft data products into larlite.

This is done using the LiteMaker module found in the uboonecode repository.

## Pre-reqs

1. [setup a uboonecode environment](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment)
2. [have larlite built and setup](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/build-and-setup-LArLite)


## Configure your uboonecode respository to build LiteMaker

By default LiteMaker is not built (because LArLite is not part of the default LArSoft environment).  So we need to tell the build environment to build it.  This involves modifying the CMakeList.txt (which configures what is to built in a given folder).

In your uboonecode repository,

  1. go to uboonecode/uboone/
  2. open CMakeLists.txt
  3. Uncomment this line:

         add_subdirectory(LiteMaker)

     What does this do?  It tells cmake to include the LiteMaker folder as part of the build.
  4. We've changed the build setup. We have to rebuild using mrb (and we'll also tell it to install the build)

         mrb i -j10

     Note: make sure you setup larlite above.  The build configuration in LiteMaker assumes the presence of LARLITE environment variables to find larlite headers and libraries.

## LArSoft/LArLite data translation

 

## Troubleshooting

### linking problems

You might see errors like this:


     [100%] Linking CXX shared library ../../lib/libuboonecode_uboone_LiteMaker.so
     CMakeFiles/uboonecode_uboone_LiteMaker.dir/ScannerAlgo.cxx.o: In function `void  
         larlite::ScannerAlgo::ScanData<MuCS::MuCSRecoData>(art::Handle<std::vector<MuCS::MuCSRecoData, 
         std::allocator<MuCS::MuCSRecoData> > > const&, larlite::event_base*)':
     /uboone/app/users/tmw/dev/v05_08_00_02_supera/srcs/uboonecode/uboone/LiteMaker/ScannerAlgo.template.h:603:
     undefined reference to `larlite::mucsreco::mucsreco(float, float, float, float, float, float, float, float, float, int, int)'

When cmake is at the 'linking' stage it is telling an executable or library of functions where to find the function and variable names the library uses.  When we get an undefined reference, it can't find those functions, nor the libraries for them. In this case, the LiteMaker library can't find the larlite version of the data product (here MuCS data). This probably means your larlite is out-dated. Go to your larlite folder, do git pull, then rebuild.
