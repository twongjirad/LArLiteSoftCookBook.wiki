### MRB got you waiting?

Usually, to build one uses

    mrb b -j

or 

    mrb i -j


These calls call cmake, which takes forever to do a bunch of checks.

One shortcut is to go into the build folder of the module you're building and type

    make install

But it's kind of annoying to switch from the module's source directory and the build folder.

One way to help is to use first set an environment variable (e.g. MY_BUILDDIR) with the build directory of interest and then also set the following alias

    alias buildthis='cd $MY_BUILDDIR && make install && cd -'

Typing this in the source directory of whatever module you're working with causes one tomove into the build directory, run make install, and then if successful go back to the source directory. If the compilation fails, type 'cd -' to go back to the source directory manually.

Warning: weird bugs can happen if one doesn't run a full 'mrb i' at some point. If things start going south in a weird way, try that first.