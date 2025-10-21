# MUSIC2 -- monofonIC - User Manual

Wiki is work in progress. If you feel that important information is missing, please get in touch or consider contributing (see CONTRIBUTING.md).

## Cloning the repository

To clone the repository using git including submodules (currently only [CLASS](https://lesgourg.github.io/class_public/class.html) is used as a submodule in order to perform the linear Einstein-Boltzmann evolution), type:
```
$ git clone https://<username>@bitbucket.org/ohahn/monofonic.git
```

You find instructions for building, configuring, and running MUSIC2 below.

## Contributing and Licensing

See file CONTRIBUTING.md on how to contribute to the development.

The software is licensed under GPL v3 (see file LICENSE).

Please note the separate licensing for Panphasia (see external/panphasia/LICENSE).

## Citing in scientific publications or presentations

If you use MUSIC2-monofonIC in your scientific work, you are required to acknowledge this by linking to this repository and citing the relevant papers:

- For total matter sims, or 3LPT/PLT related aspects: Michaux et al. 2020 [arXiv:2008.09588](https://arxiv.org/abs/2008.09588)

- For baryon+CDM sims, or PPT numerics related aspects: Hahn et al. 2020 [arXiv:2008.09124](https://arxiv.org/abs/2008.09124)

## Contents of the Manual:

* [Introduction](https://bitbucket.org/ohahn/monofonic/wiki/Introduction)
* [Installing Third-Party Libraries](https://bitbucket.org/ohahn/monofonic/wiki/InstallingLibraries) -- explains which 3rd party libraries (FFTW3, GSL, HDF5, etc.) are needed and how to install them if you don't have them. 
* [Building and running MUSIC2, compile-time options](https://bitbucket.org/ohahn/monofonic/wiki/BuildingMusic2) -- explains how to configure the code using the `CMake` tool, how to build, and which compile-time options exist, also how to execute the code.
* [The Configuration File](https://bitbucket.org/ohahn/monofonic/wiki/ConfigurationFile) -- explains the possible options and their defaults of the configuration file that controls the code functionality.
* [The Output Plugins](https://bitbucket.org/ohahn/monofonic/wiki/OutputPlugins) -- explains details of the various output modules.
* [A sample configuration file](https://bitbucket.org/ohahn/monofonic/wiki/SampleConfigurationFile)
* [Extending MUSIC2](https://bitbucket.org/ohahn/monofonic/wiki/ExtendingMUSIC2)