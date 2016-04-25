### The answer
1. [Checkout/Re-setup](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment) a uboone environment

2. Uncomment addsubdirectory(RawData) command in uboonecode/uboone/CMakeList.txt

3. Setup uboonedaq_datatypes:

     setup uboonedaq_datatypes [version] -q [qualifier] 
    

4. mrb i

### Annotated

starting in uboonecode v04_26_03 the swizzler executable is not built by default for whatever reason