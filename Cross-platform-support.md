_NeuroField_ development is currently based on Linux systems. However, _NeuroField_ has been run successfully on MacOS. Unfortunately, we have tested the code under Windows. 

Some options below

- - -

###  Windows

#### 1) Get the binary on a Linux system using `mingw-w64`

We have not tested compiling _NeuroField_ in Visual Studio or with any compiler other than GCC. We have successfully built and run NeuroField for Windows by using the mingw cross compiler, which runs on Linux. In Arch Linux, the relevant package is `mingw-w64`. After installing mingw, the compiler command is 

`x86_64-w64-mingw32-g++ -lm -Wall -O3 -msse -msse2 -msse3 -mfpmath=sse -funroll-loops -flto -m64 -std=gnu++11 -static -static-libgcc -static-libstdc++`

Most of the command flags are present from the standard compiler command, except those relating to tuning based on the native architecture. The most important thing is static linking of `libgcc` and `libstdc++`. If the static switches are omitted, you will have to find the relevant DLLs on the Linux system, and copy them along with the _NeuroField _ binary to the Windows system that _NeuroField_ is being run on. 


#### 2) If you are using 64-bit Windows 10 Anniversary Update or later (build 1607+) 

You're lucky!. [You can install a Linux subsystem under Windows](https://msdn.microsoft.com/en-us/commandline/wsl/install-win10) and run _NeuroField_ following the regular installation and compiling instructions. 


#### 3) Create a Virtual Machine 
Here are some useful links to instructions on how to get a VM going. 
* [How to run Linux software on Windows.](https://www.howtogeek.com/170870/5-ways-to-run-linux-software-on-windows/)
* [Run Ubuntu on Windows.](https://www.lifewire.com/run-ubuntu-within-windows-virtualbox-2202098)
* [Virtual Box](https://www.virtualbox.org/)

#### 4) Don't use Windows
Seriously. Don't. Just switch to Linux already.
