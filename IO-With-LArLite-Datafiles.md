If you are at this stage then you have presumably taken some events, done some sort of analysis on them, and then generated a LArLite type ROOT file. In order to access the data, use the larlite data manager tool. The general method goes as follows (in Python)

     from ROOT import larlite
     YourManagerName = larlite.storage_manager()
     YourManagerName = set_io_mode(YourManagerName.kREAD) # or kWRITE or kBOTH
     YourManagerName.add_in_filename(YourFileName)
     YourManagerName.set_in_rootdir("") #Must include even if trees are not in subdirs
     YourManagerName.open()

If you are lost at any point and want to know your options or the appropriate syntax, you can type

