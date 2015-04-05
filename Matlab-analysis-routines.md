# Matlab analysis routines

The Matlab analysis scripts have been developed on Linux, and occasionally tested in Windows. The instructions below are for a Linux system and may need to be adapted slightly for Windows. Detailed information on the Matlab routines is available in the PDF documentation.

### Example usage of Matlab helper scripts

1. Go into the folder where you ran `git clone`, and add the `neurofield` folder to your Matlab path
- To run the example configuration, you can use

        x = nf.run('neurofield/Configs/example.conf')

    This will run NeuroField, create an output file `neurofield/Configs/example.output`, parse the output file using `nf.read()` and return the resulting struct.
- You can calculate and plot the power spectrum using

        [f,P] = nf.spatial_spectrum(x)
        loglog(f,P)

### Programatically generating configuration files

It is possible to programatically generate the configuration file, which makes it easy to use `NeuroField` from within Matlab. This has been implemented for the Robinson et. al. corticothalamic model, available in the [`corticothalamic-model`](https://github.com/BrainDynamicsUSYD/corticothalamic-model) repository. Additional documentation is available [here](https://github.com/BrainDynamicsUSYD/corticothalamic-model/wiki/NeuroField-helpers)