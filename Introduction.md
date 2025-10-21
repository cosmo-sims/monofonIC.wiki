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

## How monofonIC Works Internally

This section provides a technical overview of monofonIC's internal workflow for those interested in understanding the code structure or contributing to development.

```mermaid
flowchart TD
    Start([monofonIC Started]) --> Init[Initialize MPI/OpenMP/FFTW]
    Init --> ParseConfig[Parse Configuration File]
    ParseConfig --> InitPlugins[Initialize Plugins]

    subgraph plugins[Plugin Initialization]
        InitPlugins --> RNG[RNG Plugin<br/>NGENIC/MUSIC1/PANPHASIA]
        InitPlugins --> TF[Transfer Function Plugin<br/>CLASS/CAMB/Eisenstein-Hu]
        InitPlugins --> Cosmo[Cosmology Calculator<br/>Growth factors, power spectra]
        InitPlugins --> Output[Output Plugin<br/>SWIFT/Gadget/AREPO/RAMSES]
    end

    plugins --> ReadParams[Read Setup Parameters<br/>GridRes, BoxLength, zstart, LPTorder]
    ReadParams --> AllocGrids[Allocate FFT Grids<br/>phi, phi2, phi3, A3, wnoise]
    AllocGrids --> GenNoise[Generate White Noise Field<br/>via RNG Plugin]

    GenNoise --> ApplyFix{Mode Fixing<br/>Enabled?}
    ApplyFix -->|Yes| FixModes[Apply Angulo-Pontzen Fixing<br/>Normalize amplitudes]
    ApplyFix -->|No| ApplyInv
    FixModes --> ApplyInv{Phase<br/>Inversion?}
    ApplyInv -->|Yes| InvertPhase[Invert Phases<br/>for paired simulation]
    ApplyInv -->|No| ComputePhi1
    InvertPhase --> ComputePhi1

    subgraph lpt[LPT Potential Computation]
        ComputePhi1[Compute φ⁽¹⁾<br/>= -δ/k² with transfer function]
        ComputePhi1 --> CheckOrder{LPT Order?}

        CheckOrder -->|1LPT| ScaleGrowth
        CheckOrder -->|2LPT/3LPT| ComputePhi2[Compute φ⁽²⁾]

        ComputePhi2 --> Check3LPT

        Check3LPT{3LPT?}
        Check3LPT -->|No| ScaleGrowth
        Check3LPT -->|Yes| ComputePhi3[Compute φ⁽³⁾<br/>Triple convolutions]
        ComputePhi3 --> ComputeA3[Compute A3 Transverse Terms<br/>Curl corrections]
        ComputeA3 --> ScaleGrowth[Scale All Potentials<br/>with Growth Factors D₊ᵃ]
    end

    ScaleGrowth --> SpeciesLoop{For Each Species<br/>DM, Baryons}

    subgraph species[Species Processing Loop]
        SpeciesLoop --> CheckOutput{Output Type?}

        CheckOutput -->|Particles| CompDisp[Compute Displacements<br/>x = q + ∇φ⁽¹⁾ + ∇φ⁽²⁾ + ∇φ⁽³⁾ + ∇×A3]
        CheckOutput -->|Lagrangian Grid| CompDisp
        CheckOutput -->|Eulerian Grid PPT| CompPPT[Compute PPT Fields<br/>ψ evolution, density, velocity]

        CompDisp --> CompVel[Compute Velocities<br/>v = dq/dt with growth rates]
        CompVel --> CheckBaryons{Baryons +<br/>Vrel?}
        CheckBaryons -->|Yes| AddVBC[Add Baryon-CDM<br/>Relative Velocity]
        CheckBaryons -->|No| GenParticles
        AddVBC --> GenParticles

        GenParticles{Generate<br/>Particles?}
        GenParticles -->|Yes| CreateLattice[Create Particle Lattice<br/>sc/bcc/fcc/glass]
        GenParticles -->|No| WriteGrid[Write Grid Data<br/>to Output Plugin]
        CreateLattice --> SetMasses{Baryons?}
        SetMasses -->|Yes| VaryMasses[Set Variable Masses<br/>from density field]
        SetMasses -->|No| WriteParticles
        VaryMasses --> WriteParticles[Write Particle Data<br/>to Output Plugin]

        CompPPT --> WritePPT[Write PPT Fields<br/>Eulerian ρ, v]

        WriteParticles --> CheckMore{More<br/>Species?}
        WriteGrid --> CheckMore
        WritePPT --> CheckMore
        CheckMore -->|Yes| SpeciesLoop
    end

    CheckMore -->|No| Finalize[Write Power Spectra<br/>Diagnostics]
    Finalize --> Cleanup[Cleanup & MPI Finalize]
    Cleanup --> End([Done])

    style Start fill:#e1f5ff
    style End fill:#d4edda
    style lpt fill:#fff3cd
    style species fill:#f8d7da
    style plugins fill:#d1ecf1
```

## The future

**If you want to contribute to the future development of MUSIC2, or are thinking about a possible research project in its context, don't hesitate to get in touch.**