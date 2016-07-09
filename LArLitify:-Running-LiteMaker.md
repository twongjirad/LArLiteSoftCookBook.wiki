The goal is to convert larsoft data products into larlite.

This is done using the LiteMaker module found in the uboonecode repository.

### pre-reqs

1. [setup a uboonecode environment](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment)
2. [have larlite built and setup](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/build-and-setup-LArLite)


### configure your uboonecode respository to build LiteMaker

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