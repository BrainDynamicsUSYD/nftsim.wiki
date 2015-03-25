# So you just downloaded NeuroField...

Here's how to get started

0. **Print out or open the manual** `Documentation/user.pdf`
0. Make sure you are using GCC 4.8 or higher, as the code requires the C++11 random libraries. If you are working in the School of Physics at USYD, [follow these instructions](https://github.com/BrainDynamicsUSYD/neurofield/wiki/Getting-GCC-in-Physics)
0. Open a terminal, go into the `neurofield` folder, and type `make` to build the project
0. Do a test run

        ./Release/NeuroField -i Configs/example.conf -o example.output

   This will run the configuration file `example.conf` inside the `Configs` folder, and generate `example.output`. You should look at both of these in a text editor
0. Congratulations, you have now used NeuroField! The next step is to [get started with the Matlab analysis routines](https://github.com/BrainDynamicsUSYD/neurofield/wiki/Matlab-analysis-routines)
0. Don't forget to examine and run more of the example configurations included in the `Configs` folder