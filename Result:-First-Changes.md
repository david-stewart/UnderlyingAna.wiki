The first set of changes are implemented about as proposed with commit 4a5d364. The code now:

* Takes an input file (default "user.i") which contains an input keyword "ofil" along with the following variable number of command line arguments. Note that with the exception of the first argument, all of the others simply overwrite the value of the keyword given in the actual input file:

    (1) input file name (alternate from "user.i")

    (2) output root file name

    (3) trigger name

    (4) input file (may use pattern matching/globbing)

    (5) systematics parameter "IntTowScale"

    (6) parameter mEffUn
