* First, [setup a uboonecode environment](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment) the swizzler.  Sometimes the swizzler is disabled from the build.  Checkout [this](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/get-the-swizzler-and-rawdigitswriter-to-build) in case it happens.
* Second, choose the correct type fcl file:
      *   uboonecode/uboone/RawData/util/job/swizzle.fcl: This is plain old swizzling, i.e. every event is saved. But as of v4_27_01, I think it's broken.
      *  uboonecode/uboone/RawData/util/job/swizzle_with_filter.fcl: This selects events using an optical filter.  If the above is broken just remove the filter and save everything.
* Find some data to run on:
      *   Stumble around for the [data](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Where-the-data-lives)
      *   Use [SAM](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Do-a-SAM-query). *Recommended*
* Run it

