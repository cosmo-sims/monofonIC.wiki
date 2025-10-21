# The monofonIC User Manual

Wiki is work in progress. If you feel that important information is missing, please get in touch or consider contributing (see CONTRIBUTING.md).

## Prerequisites

Before using monofonIC, ensure you have:

### Required Software
- **Operating System**: Linux or macOS
- **Compiler**: C++14 compatible (GCC 7+, Clang 5+, or Intel C++)
- **Build System**: CMake 3.9 or newer
- **Libraries**: FFTW3, GSL (required); HDF5 (strongly recommended)
- **Parallelization**: OpenMP (for threading); MPI (optional, for distributed runs)

### Required Knowledge
- Basic command line usage (compiling software, editing files)
- Understanding of cosmological simulations (initial conditions, N-body codes)
- Familiarity with configuration files and simulation parameters

### Recommended Reading
If you're new to cosmological initial conditions or Lagrangian perturbation theory:
- See our [Introduction](https://github.com/cosmo-sims/monofonIC/wiki/Introduction) for motivation and features
- Check the [Glossary](https://github.com/cosmo-sims/monofonIC/wiki/Glossary) for technical terminology
- Review [Michaux et al. 2020](https://arxiv.org/abs/2008.09588) and [Hahn et al. 2020](https://arxiv.org/abs/2008.09124) for scientific background

## Cloning the repository

To clone the repository using git including submodules (currently only [CLASS](https://lesgourg.github.io/class_public/class.html) is used as a submodule in order to perform the linear Einstein-Boltzmann evolution), type:
```
$ git clone git@github.com:cosmo-sims/monofonIC.git
```

You find instructions for building, configuring, and running monofonIC below.

## Workflow Overview

The following diagram shows the typical workflow for generating initial conditions with monofonIC:

```mermaid
graph LR
    A[Install Dependencies<br/>FFTW3, GSL, HDF5] --> B[Clone Repository<br/>with --recurse-submodules]
    B --> C[Build with CMake<br/>configure compile options]
    C --> D[Edit Configuration File<br/>cosmology, resolution, output]
    D --> E[Run monofonIC<br/>./monofonIC config.conf]
    E --> F[Initial Conditions Generated<br/>HDF5/Gadget/RAMSES format]
    F --> G[Run Simulation<br/>SWIFT/Gadget/RAMSES/etc.]

    style A fill:#e1f5ff
    style F fill:#d4edda
    style G fill:#fff3cd
```

**Color guide**: Blue = Setup, Green = Output ready, Yellow = Next steps

## Contents of the Manual

### Getting Started

Start here if you're new to monofonIC:

* **[Quick Start Guide](https://github.com/cosmo-sims/monofonIC/wiki/QuickStart)** -- get up and running in 30 minutes with a working example
* **[Introduction](https://github.com/cosmo-sims/monofonIC/wiki/Introduction)** -- features, motivation, and scientific background
* **[Installing Third-Party Libraries](https://github.com/cosmo-sims/monofonIC/wiki/Installing-3rd-party-libraries)** -- how to install FFTW3, GSL, HDF5 if not already available
* **[Building MUSIC2](https://github.com/cosmo-sims/monofonIC/wiki/BuildingMusic2)** -- CMake configuration, compile-time options, building the code

### User Guide

Essential documentation for generating initial conditions:

* **[Running MUSIC2](https://github.com/cosmo-sims/monofonIC/wiki/RunningMusic2)** -- how to execute monofonIC and use MPI parallelization
* **[The Configuration File](https://github.com/cosmo-sims/monofonIC/wiki/monofonIC-configuration-files)** -- complete reference of all configuration options and parameters
* **[Output Plugins](https://github.com/cosmo-sims/monofonIC/wiki/Output-Plugins)** -- details of output formats for different simulation codes

### Reference

Detailed reference material:

* **[Sample Configuration File](https://github.com/cosmo-sims/monofonIC/wiki/SampleConfigurationFile)** -- annotated example configuration
* **[Glossary](https://github.com/cosmo-sims/monofonIC/wiki/Glossary)** -- technical terms and concepts explained
* **[Extending MUSIC2](https://github.com/cosmo-sims/monofonIC/wiki/ExtendingMUSIC2)** -- how to add new plugins and modules

## Contributing and Licensing

See file [CONTRIBUTING.md](https://github.com/cosmo-sims/monofonIC/blob/master/CONTRIBUTING.md) on how to contribute to the development.

The software is licensed under GPL v3 (see file LICENSE).

Please note the separate licensing for Panphasia (see [external/panphasia/LICENSE](https://github.com/cosmo-sims/monofonIC/blob/master/external/panphasia/LICENSE)).

## Citing in scientific publications or presentations

If you use MUSIC2-monofonIC in your scientific work, you are required to acknowledge this by linking to this repository and citing the relevant papers:

- For total matter sims, or 3LPT/PLT related aspects: Michaux et al. 2020 [arXiv:2008.09588](https://arxiv.org/abs/2008.09588)

- For baryon+CDM sims, or PPT numerics related aspects: Hahn et al. 2020 [arXiv:2008.09124](https://arxiv.org/abs/2008.09124)

