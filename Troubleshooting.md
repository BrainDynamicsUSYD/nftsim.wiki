##### Compiling: suffix or operands invalid

We have seen this error on some of the newest School of Physics machines. The error looks like

    Error: suffix or operands invalid for `vbroadcastsd'

As a temporary fix, remove the `march=native` and `mtune=native` switches from the GCC command in the Makefile