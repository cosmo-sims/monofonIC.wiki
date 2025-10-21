# The monofonIC User Manual

Wiki is work in progress. If you feel that important information is missing, please get in touch or consider contributing (see CONTRIBUTING.md).

## Cloning the repository

To clone the repository using git including submodules (currently only [CLASS](https://lesgourg.github.io/class_public/class.html) is used as a submodule in order to perform the linear Einstein-Boltzmann evolution), type:
```
$ git clone git@github.com:cosmo-sims/monofonIC.git
```

You find instructions for building, configuring, and running monofonIC below.

## Contents of the Manual:

* [Introduction](https://github.com/cosmo-sims/monofonIC/wiki/Introduction)
* [Installing Third-Party Libraries](https://github.com/cosmo-sims/monofonIC/wiki/InstallingLibraries) -- explains which 3rd party libraries (FFTW3, GSL, HDF5, etc.) are needed and how to install them if you don't have them. 
* [Building and running MUSIC2, compile-time options](https://github.com/cosmo-sims/monofonIC/wiki/BuildingMusic2) -- explains how to configure the code using the `CMake` tool, how to build, and which compile-time options exist, also how to execute the code.
* [The Configuration File](https://github.com/cosmo-sims/monofonIC/wiki/ConfigurationFile) -- explains the possible options and their defaults of the configuration file that controls the code functionality.
* [The Output Plugins](https://github.com/cosmo-sims/monofonIC/wiki/OutputPlugins) -- explains details of the various output modules.
* [A sample configuration file](https://github.com/cosmo-sims/monofonIC/wiki/SampleConfigurationFile)
* [Extending MUSIC2](https://github.com/cosmo-sims/monofonIC/wiki/ExtendingMUSIC2)

## Contributing and Licensing

See file [CONTRIBUTING.md](https://github.com/cosmo-sims/monofonIC/blob/master/CONTRIBUTING.md) on how to contribute to the development.

The software is licensed under GPL v3 (see file LICENSE).

Please note the separate licensing for Panphasia (see [external/panphasia/LICENSE](https://github.com/cosmo-sims/monofonIC/blob/master/external/panphasia/LICENSE)).

## Citing in scientific publications or presentations

If you use MUSIC2-monofonIC in your scientific work, you are required to acknowledge this by linking to this repository and citing the relevant papers:

- For total matter sims, or 3LPT/PLT related aspects: Michaux et al. 2020 [arXiv:2008.09588](https://arxiv.org/abs/2008.09588)

- For baryon+CDM sims, or PPT numerics related aspects: Hahn et al. 2020 [arXiv:2008.09124](https://arxiv.org/abs/2008.09124)

