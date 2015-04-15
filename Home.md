# NeuroField Setup Walkthrough

Here's how to get started

1. Download a copy of NeuroField using `git`. If you haven't done this before, [follow these instructions.](Downloading-from-GitHub)
- **Print out or open the manual** - it's in the Documentation folder
- Make sure you are using GCC 4.8 or higher, as the code requires the C++11 random libraries. If you are working in the School of Physics at USYD, [follow these instructions](https://github.com/BrainDynamicsUSYD/Documentation/wiki/Getting-GCC-in-Physics)
- Want to use NeuroField on Windows or Mac OS? [Go here first.](Cross-platform-support)
- Open a terminal, go into the `neurofield` folder, and type `make` to build the project. [Having trouble compiling?](Troubleshooting)
- Do a test run

        ./bin/NeuroField -i Configs/example.conf -o example.output

   This will run the configuration file `example.conf` inside the `Configs` folder, and generate `example.output`. You should look at both of these in a text editor.
- Congratulations, you have now used NeuroField! 

##### Things to do next
- Read through the manual for more detailed information about configuration options, model specification, and the files that are included in the repository.
- Try out the [Matlab analysis routines.](Matlab-analysis-routines)
- Run more of the example configurations included in the `Configs` folder.
- Use NeuroField with the Robinson et. al. corticothalamic model by downloading [`corticothalamic-model`](https://github.com/BrainDynamicsUSYD/corticothalamic-model) and using the [included NeuroField functionality](https://github.com/BrainDynamicsUSYD/corticothalamic-model/wiki/NeuroField-helpers)
- Want to contribute to NeuroField? [Go here first.](How-to-contribute-code-to-NeuroField)