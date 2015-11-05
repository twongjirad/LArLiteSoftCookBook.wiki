### the answer
1. [Checkout/Re-setup](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment) a uboone environment

2. uncomment addsubdirectory(RawData) command in uboonecode/uboone/CMakeList.txt

3. setup uboonedaq_datatypes:

    setup uboonedaq_datatypes [version] -q [qualifier] 
    

4. mrb i

### annotated

starting in uboonecode v04_26_03 the swizzler executable is not built by default for whatever reason