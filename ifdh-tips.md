`/pnfs` is not your normal drive.  We're suppose to use `ifdh` commands.  To get a list of them type

    ifdh --help

## remove multiple files from a directory and then directory

     find /pnfs/directory/* | xargs -n 1 ifdh rm
     ifdh rmdir /pnfs/directory/

