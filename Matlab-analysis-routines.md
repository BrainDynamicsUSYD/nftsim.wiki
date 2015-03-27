# Matlab analysis routines

The Matlab analysis scripts have been developed on Linux, and occasionally tested in Windows. The instructions below are for a Linux system and may need to be adapted slightly for Windows. 

Please refer to `User.pdf` in the documentation for a detailed description of available analysis routines.

To generate the analytic spectrum for the corticothalamic model, you may need to compile `mex_ve_root.c`. To do this, within Matlab go into the `Matlab_structures/+model` folder and type `mex mex_ve_root.c` in the Matlab command window. If you have any problems with this step, your mex compiler is probably not set up correctly and you will need to search for instructions on how to configure Matlab's mex compiler on your system. 

### Example usage of Matlab helper scripts

1. Open Matlab and change to the `neurofield` main directory
2. Right click on the `Helper_scripts` folder and add it to the path
3. Optionally right click on the `Matlab_structures` folder and add it to the path, to enable automatic generation of configuration files for the corticothalamic model from Matlab variables
4. Load `Matlab_structures/parameters.mat`. If you get an error like

        Warning: Variable 'ec' originally saved as a params cannot be instantiated 
        as an object and will be read in as a uint32. 

    this means you have not correctly added the `Matlab_structures` folder to the path
5. You now have several variables corresponding to corticothalamic parameter values for different arousal states. To simulate wake with eyes closed, use

        nf = nf_eirs(ec)

    If you have an error `/bin/bash: ./NeuroField: No such file or directory` this is because `nf_run` does not know where your NeuroField binary is. The easiest solution is to should create a symlink to NeuroField in the current directory. You should be able to type in the Matlab command window 

        !ln -s ./Release/NeuroField

    If you are on Windows, the easiest solution is to place `NeuroField.exe` in the main NeuroField folder.
6. To plot the analytic spectrum, you can type

        ec.spectrum

   which will calculate and plot the power spectrum using the `spectrum()` method of the `params` class
7. To superimpose the NeuroField calculation, type

        [f,P] = nf_spatial_spectrum(nf)
        loglog(f,P)