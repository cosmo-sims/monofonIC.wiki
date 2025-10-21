# MUSIC2-monofonIC -- for single resolution simulations

**BEWARE: This software package is currently in a beta testing phase! Proceed with caution before using it for large-scale simulations.**

## Why a single-resolution version of MUSIC?

While the original [MUSIC code](https://bitbucket.org/ohahn/music) was designed to provide initial conditions for zoom initial conditions, which are most important for galaxy formation simulations, it was always limited for applications to large-scale cosmological simulations (mostly by practical means, such as no MPI parallelism, which requires a lot of memory/node to generate ICs). After all, excellent codes for non-zoom ICs existed, such as [Pueblas & Scoccimarro's 2LPT-IC code](https://cosmo.nyu.edu/roman/2LPT/), rendering the need for yet another tool a low priority.

With the need for ever increasing precision of theoretical predictions, it seems now necessary to go to higher order perturbation theory (PT) to achieve good convergence (particularly in higher order statistics). You can read a lot about this aspect in our recent paper Michaux et al. (2020) where we demonstrate the impact of discreteness errors and higher order (3LPT) on simulation results.  

In addition, an accurate treatment of baryons (and possibly further components in the future) within an LPT framework has been missing from all IC generators. Thanks to recent progress (see Rampf et al. 2020), we know now how we can include at least some aspects in a rigorous LPT framework. Also, PPT (Uhlemann et al. 2019, Rampf et al. 2020) can be used to put Eulerian baryon fields on the same PT footing as Lagrangian fluid elements with LPT (see also Hahn et al. 2020).

Finally, we grew tired of having to run an Einstein-Boltzmann code (such as CAMB or CLASS) first, and then making sure that the output is consistently used in the IC generation.

Since many of these aspects are arguably more important for simulations which focus on cosmology, rather than galaxy formation, we decided that the first incarnation of MUSIC2 shall be limited to single resolution simulations only (i.e. no zooms yet). We called this version 'monofonIC' to stay with the 'MUSIC' theme.

In addition, this version with its high order LPT/PPT implementations can be used for rapid predictions of large-scale structure (use e.g. the generic HDF5 output format to get CDM and baryon density and velocity fields).

## The current status

The current version of monofonIC MUSIC2 has the following features (the list is growing, so check back):

- Support for up to 3rd order Lagrangian perturbation theory (i.e. 1,2, and 3LPT)

- Support for PPT (Semiclassical PT for Eulerian grids) up to 2nd order

- Support for mixed CDM+baryon sims 

- Multiple Einstein-Boltzmann modules: direct interface with [CLASS](https://lesgourg.github.io/class_public/class.html), file input from CAMB, and fitting formulae (Eisenstein&Hu).

- Multiple output modules for RAMSES, Arepo, SWIFT, and Gadget-2/3, and HACC via plugins. 

- Multiple random number modules (MUSIC1, NGenIC, Panphasia,...) (A new MUSIC2 module is in development)

- Multiple pre-IC modules (various Bravais lattices, glass)

- Hybrid parallelization with MPI+OpenMP/threads.
    
- Requires FFTW v3, GSL (and HDF5 for output for some codes), as well as a CMake build system.

New modules/plugins can be easily added (see how to contribute in CONTRIBUTING.md file)


## Contributors

- HACC file format plugin: Michael Buehlmann
- primordial non-Gaussianity support: Thomas Montandon, Adrian Gutierrez
- PANPHASIA2 module: Adrian Jenkins

## Citing in scientific publications or presentations

If you use MUSIC2-monofonIC in your scientific work, you are required to acknowledge this by linking to this repository and citing the relevant papers:

- For total matter sims, or 3LPT/PLT related aspects: Michaux et al. 2020 [arXiv:2008.09588](https://arxiv.org/abs/2008.09588)

- For baryon+CDM sims, or PPT numerics related aspects: Hahn et al. 2020 [arXiv:2008.09124](https://arxiv.org/abs/2008.09124)

## The future

There will ultimately also be a zoom version of MUSIC2 again, hopefully in 2022, so stay tuned.

**If you want to contribute to the future development of MUSIC2, or are thinking about a possible research project in its context, don't hesitate to get in touch.**