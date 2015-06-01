### Compiling

#####  Error: suffix or operands invalid for (something), Error: no such instruction:

We have seen this error on some of the newest School of Physics machines. The error looks like

    /tmp/ccbp1n2t.s:2093: Error: suffix or operands invalid for `vpand'

or

    /tmp/ccOwep2t.s:4537: Error: no such instruction: `vpermpd $27,(%rdi),%ymm4'

The root cause of this problem is an old version of the `as` tool included in GNU binutils. If you are on a School of Physics system, this problem can be resolved by [using John's version](https://github.com/BrainDynamicsUSYD/Documentation/wiki/Getting-GCC-in-Physics). If you are managing your own system, you should ensure that the `binutils` package is up to date. As a temporary solution, this can be fixed by removing the `march=native` and `mtune=native` switches from the GCC command in the Makefile