The first set of changes (quick) are simply ease of use, documentation, and maintainability. To change:

* Remove un-used modules

* Modify input/output:

     1. Use an input file which the user can specify from the command line. If no file is specified, then default to "user.i" or "user.c" (for user.input or user.copy). Also may input a path name, e.g. "<path>/", at which point the program will look for <path>/user.i or <path>/user.c. If an input file cannot be found then the program will exit on an error.

     2. One of the input parameters will be the output directory. When run, the program will echo the input file into the output directory as "user.c", as well as print the actual parameters as-read from the input file.

Note that two C++ libraries have already been written for this purpose. The result is that there is a module which can read the input file which is formatted line by line as:

"<keyword>   value [comments]"

(optionally, comment lines begin with //)

The program itself then reads the input file to an object whose members are the "keywords". E.g. if the input file has two input lines read as "VzCut    30" and a line reading "VzDiffCut   5" and this file is read into the input reader object "user", then these values are accessed as "user.VzCut" and "user.VzDiffCut" in the source code.