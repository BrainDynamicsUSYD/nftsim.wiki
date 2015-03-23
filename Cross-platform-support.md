NeuroField development is currently based on Linux systems, and we are primarily focused on supporting the Linux platform. However, NeuroField has been run successfully on Mac OS and Windows. 

- - -

### Mac OS

The default compiler command in the makefile is targeted for GCC 4.8 on Linux. We have tested using GCC 4.9 on Mac OS 10.10. The compiler command provided in the makefile is

`g++-4.9 -lm -O3 -std=c++11`

where `g++-4.9` is the particular binary for GCC on that system. It is essential that the C++11 standard is selected. The command switches missing on Mac OS largely relate to SSE optimization.

- - -

###  Windows

We have not tested compiling NeuroField in Visual Studio or with any compiler other than GCC. We have successfully built and run NeuroField for Windows by using the mingw cross compiler, which runs on Linux. In Arch Linux, the relevant package is `mingw-w64`. After installing mingw, the compiler command is 

`x86_64-w64-mingw32-g++ -lm -Wall -O3 -msse -msse2 -msse3 -mfpmath=sse -funroll-loops -flto -m64 -std=gnu++11 -static -static-libgcc -static-libstdc++`

Most of the command flags are present from the standard compiler command, except those relating to tuning based on the native architecture. The most important thing is static linking of `libgcc` and `libstdc++`. If the static switches are omitted, you will have to find the relevant DLLs on the Linux system, and copy them along with the NeuroField binary to the Windows system that NeuroField is being run on. 