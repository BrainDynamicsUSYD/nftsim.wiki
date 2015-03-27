### Compiling

#####  Error: suffix or operands invalid for (something), Error: no such instruction:

We have seen this error on some of the newest School of Physics machines. The error looks like

    /tmp/ccbp1n2t.s:2093: Error: suffix or operands invalid for `vpand'

or

    /tmp/ccOwep2t.s:4537: Error: no such instruction: `vpermpd $27,(%rdi),%ymm4'

This can be fixed by removing the `march=native` and `mtune=native` switches from the GCC command in the Makefile