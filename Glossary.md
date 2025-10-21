# Glossary of Terms

This glossary explains technical terms and concepts used throughout the monofonIC documentation. Terms are organized by category for easier reference.

## Perturbation Theory

### LPT (Lagrangian Perturbation Theory)
A theoretical framework for tracking the evolution of dark matter particles in an expanding universe by computing perturbations to their trajectories in Lagrangian (comoving) coordinates. monofonIC supports:

- **1LPT**: First-order (linear) approximation = Ze'dovich approximation - fastest but least accurate
- **2LPT**: Second-order approximation - good balance of speed and accuracy, widely used
- **3LPT**: Third-order approximation - most accurate for particle-based simulations, recommended for precision cosmology. Advantage over 2LPT is smaller transients and better convergence of higher-order statistics but typically requires start at lower redshift to have effect. See [Michaux et al. 2020](https://arxiv.org/abs/2008.09588) for details.

Higher orders reduce truncation errors and improve convergence of statistics. See [Michaux et al. 2020](https://arxiv.org/abs/2008.09588) for performance comparison.

### PPT (Eulerian Perturbation Theory)
Perturbation theory formulated on Eulerian (fixed) grids rather than Lagrangian particles. Used for generating baryon density and velocity fields in grid-based codes. monofonIC supports PPT up to 2nd order. See [Hahn et al. 2020](https://arxiv.org/abs/2008.09124) for details of this as a method for ICs, see [Uhlemann et al. 2019](https://arxiv.org/abs/1812.05633) for theoretical background.

### PLT (Particle Linear Theory)
A correction module that suppresses particle discreteness errors at early times by applying linear theory corrections (see [Lehman et al. 2016](https://arxiv.org/abs/1605.02333)). Enable with `ENABLE_PLT` compile-time option. This is however not recommend (and has not been tested for a long time) so *use at your own risk*.

### SPT (Standard Perturbation Theory)
The classical Eulerian perturbation theory approach. In monofonIC, you can choose between PPT (recommended) and SPT for GRAFIC2/RAMSES output via the `grafic_use_SPT` option. When SPT is chosen, then the input density field is Gaussian, when PPT is chosen, the input density field is non-Gaussian (due to the mapping from Lagrangian to Eulerian space via the propagator).

## Cosmology and Transfer Functions

### Transfer Function
A function T(k) describing how density perturbations at different scales (wavenumbers k) evolve from the early universe to a given redshift. Encodes physics of radiation-matter transition, baryon acoustic oscillations, etc. monofonIC supports multiple methods for computing transfer functions.

### Einstein-Boltzmann Solver
A code that solves the coupled Einstein and Boltzmann equations governing the evolution of perturbations in the early universe. monofonIC interfaces with:

- **CLASS** (Cosmic Linear Anisotropy Solving System) - recommended, direct interface via submodule, i.e. CLASS is cloned and compiled along with monofonIC and used internally.
- **CAMB** (Code for Anisotropies in the Microwave Background) - via file input, i.e. you have to run CAMB separately and provide transfer function files.

### Power Spectrum
The variance of density fluctuations as a function of scale, P(k). Determines the amplitude of initial perturbations. Can be normalized via `sigma_8` (variance at 8 Mpc/h) or `A_s` (primordial amplitude).

### Neutrino Species
- **N_ur**: Number of ultra-relativistic (massless) neutrino species
- **m_nu1, m_nu2, m_nu3**: Masses of individual neutrino species in eV

## Particle Loading and Initial Configurations

### Particle Load Types
The `ParticleLoad` option controls the initial particle distribution:

- **sc** (Simple Cubic): One particle per grid cell - standard choice (1x particle count)
- **bcc** (Body-Centered Cubic): Adds particle at cell centers - 2x particle count
- **fcc** (Face-Centered Cubic): Higher order lattice - 4x particle count
- **glass**: Load from pre-computed glass-like distribution (need to provide glass file, can tile to higher resolution)
- **masked**: Selectively place particles using bit masks

When `DoBaryons = yes`, only `sc` and `fcc` are supported since baryons are placed at cell centers.

### Glass Distribution
A low-noise, quasi-random particle distribution created by evolving particles with inverted gravity until forces balance. Has no preferred directions but higher small scale noise (power spectrum ~ k^4) compared to regular lattices. 

## Technical Terms

### Convolver Type
Controls accuracy vs speed in computing nonlinear terms:

- **ORSZAG**: Uses Orszag's 3/2 padding for proper dealiasing - accurate but slower and uses more memory
- **NAIVE**: No dealiasing - faster with smaller memory footprint but introduces errors in higher-order terms

Set via `CONVOLVER_TYPE` compile-time option.

### Mode Fixing
A variance reduction technique ([Angulo & Pontzen 2016](https://arxiv.org/abs/1603.05253)) that fixes the amplitude of low-frequency modes to their expected values. Enable with `DoFixing = yes` to reduce cosmic variance in finite simulation volumes.

### Phase Inversion / Paired Simulations
Running two simulations with inverted initial phases (`DoInversion = yes`) creates paired realizations that share the same large-scale structure but with opposite perturbations to reduce cosmic variance when averaged.

### White Noise Field
A random field with equal power at all scales, used as the starting point for generating correlated density fields. monofonIC supports multiple random number generators (RNG):

- **NGENIC**: Compatible with original N-GenIC and 2LPT codes
- **MUSIC1**: Multi-scale generator from MUSIC version 1 (not yet MPI parallel)
- **PANPHASIA**: Hierarchical Gaussian white noise field allowing multi-resolution simulations ([separate license](http://icc.dur.ac.uk/Panphasia.php))

## Simulation Components

### CDM (Cold Dark Matter / )
Non-relativistic dark matter component - the primary component in most cosmological simulations. Always included in monofonIC initial conditions.

### Baryons
Ordinary matter (protons, neutrons, electrons). Enable with `DoBaryons = yes`. monofonIC can include:
- Separate baryon particle distribution
- Baryon-CDM relative velocity (`DoBaryonVrel = yes`) - the decaying mode from recombination

### Back-scaling
monofonIC computes transfer functions at a target redshift (`ztarget`, typically z=0) then scales back to the starting redshift (`zstart`) using the linear growth function with $D_+(z)$. The `ZeroRadiation` option controls whether radiation density is included in this back-scaling (if you include it, then your forward simulation code must also account for it).

## Output Formats and File Types

### HDF5 (Hierarchical Data Format)
A flexible binary file format for storing large scientific datasets. Used by most monofonIC output plugins. Tool: `h5glance` or `h5dump` for inspection.

### GRAFIC2
A Fortran unformatted binary format used by RAMSES.

### GenericIO
A parallel I/O library and format used by the HACC (Hardware Accelerated Cosmology Code) simulation framework.

### Output Plugins
monofonIC uses a plugin architecture for output formats:
- `generic`: Simple HDF5 format for testing/analysis
- `gadget2`: Fortran unformatted binary (Gadget-2/3)
- `gadget_hdf5`: HDF5 format for Gadget-2/3/4
- `SWIFT`: HDF5 format for SWIFT code (single file, no h-factors)
- `AREPO`: HDF5 format for Arepo (similar to gadget_hdf5)
- `grafic2`: RAMSES-compatible format
- `genericio`: HACC-compatible format (requires MPI)

## Numerical Parameters

### GridRes
Number of grid cells per linear dimension used for calculations. Also determines particle count for `sc` lattice:
- Total particles (sc) = GridRes³
- Total particles (bcc) = 2 × GridRes³
- Total particles (fcc) = 4 × GridRes³

### BoxLength
Physical size of the simulation box in comoving Mpc/h (Megaparsecs divided by the dimensionless Hubble parameter h).

### zstart
Starting redshift for the simulation. Initial conditions are generated at this redshift and should be chosen such that LPT/PPT is still valid (typically z > 20 for high-resolution runs).

### ztarget
Target redshift for transfer function computation (typically z = 0). monofonIC computes the transfer function at this redshift and back-scales to `zstart`.

## Primordial Non-Gaussianity

### fNL (local-type)
Parameter controlling quadratic (second-order) corrections to the primordial Gaussian potential. Default: 0.0 (Gaussian initial conditions). See [Planck 2018 results](https://arxiv.org/abs/1905.05697) for observational constraints.

### gNL (local-type)
Parameter controlling cubic (third-order) corrections to the primordial Gaussian potential. Default: 0.0.

## Parallelization

### MPI (Message Passing Interface)
Standard for distributed memory parallelism across multiple nodes. Enable with `ENABLE_MPI` compile option. Run with `mpirun -np <N> ./monofonIC config.conf`.

### OpenMP / Threading
Shared memory parallelism within a single node. Control via `NumThreads` in the `[execution]` section. Total cores used = MPI tasks × NumThreads.

### Hybrid Parallelization
monofonIC supports MPI + OpenMP, allowing efficient use of multi-node, multi-core architectures.

## Further Reading

For detailed scientific background, see:

- [Michaux et al. 2020](https://arxiv.org/abs/2008.09588) - 3LPT and PLT implementations
- [Hahn et al. 2020](https://arxiv.org/abs/2008.09124) - Baryon+CDM and PPT numerics
- Sections of N-body review paper by [Angulo & Hahn (2022)](https://arxiv.org/abs/2112.05165) 