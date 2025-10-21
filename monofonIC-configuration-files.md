# The configuration file
The MUSIC configuration file is organized into sections, whose names appear in square brackets and options, which are assigned a value with the equal '=' operator. Currently, the following sections exist:

| section tag  |  description |
|------|--------------|
|  [setup]  |  General setup for the simulation box and the refinement hierarchy as well as code behavior control. |
|  [cosmology]  | Cosmological parameters and the transfer function are defined here. |
|  [random]  |  The random seeds and the behavior of the random number generator.  |
|  [output]  |  The output plug-in is selected and parameters for output  |
|  [execution] | All system and execution relevant options go here. |


## The [setup] Section
General setup for the simulation box as well as code behaviour control is defined using the options available in this section.

| key  |  description | type |
| ---------- | ------------ | ---- |
| GridRes | Number of grid cells per linear dimension for calculations (= particles for sc initial load) | int |
| BoxLength | The size of the full simulation box in comoving Mpc/h | real |
| zstart | The starting redshift for the simulation | real |
| LPTorder | order of the LPT truncation (1,2, or 3) | int |
| DoBaryons | Set to yes if also initial conditions for baryons shall be generated (default:false) | bool |
| DoBaryonVrel | Set to yes if relative velocity decaying mode between CDM and baryons shall be included at first order (default:false) | bool |
| DoFixing | Perform mode amplitude fixing à la Angulo&Pontzen to reduce cosmic variance (default:false) | bool |
| DoInversion | Invert initial potential to run a 'paired' simulation (default:false) | bool |
| DoRemoveCornerModes | Remove corner modes (zero delta_k for \|k\| > kNy_1D) (default:false) | bool |
| ParticleLoad | Initial particle pre-IC load, can be 'sc' (1x), 'bcc' (2x), 'fcc' (4x) (increases number of particles by indicated factor), 'glass', or 'masked'. When baryons are enabled, only 'sc' and 'fcc' are possible. | string |
| ParticleMaskType | If `ParticleLoad = masked` then this specifies the bit mask for particle mask (0=center, 1=center+edges, 2=center+faces, 3=center+edges+faces) | int |
| GlassFileName | if `ParticleLoad = glass` then this specifies the glass particle file (Gadget HDF5 file) | string |
| GlassTiles | if `ParticleLoad = glass` then this specifies how many times the glass load shall be replicated per linear dimension | int |

## The [cosmology] section
This section controls the cosmological paramters to be used as well as the transfer function used to initialise the perturbations.

| key  |  description | type |
| ---------- | ------------ | ---- |
| transfer | Transfer function module, can be `CLASS`, `CAMB_file`, `eisenstein` or custom module (see below)  | string |
| ztarget | target redshift of the simulation, back-scaling will be performed from there to `zstart` | real |
| ZeroRadiation | For Back-scaling. This will set Omega_r to zero instead of the value inferred from Neff and Tcmb, use if simulation code does not include Omega_r. | real |

Instead of specifying specific cosmological parameters, it is possible to directly load parameter sets as given from recent publications.

| key  |  description | type |
| ---------- | ------------ | ---- |
| ParameterSet | Choose from pre-defined sets of parameters (see below), or set to `none` to specify parameters manually. Default: `none` | string |

### Available Parameter Sets

monofonIC includes pre-defined cosmological parameter sets from Planck 2018 (see [Planck Legacy Archive](https://wiki.cosmos.esa.int/planck-legacy-archive/images/b/be/Baseline_params_table_2018_68pc.pdf)):

| ParameterSet | Description | Baseline |
| ------------ | ----------- | -------- |
| `Planck2018EE` | Planck 2018 baseline using TT,TE,EE+lowE+lensing | 2.17 |
| `Planck2018EE+BAO` | Planck 2018 baseline + BAO data | 2.18 |
| `Planck2018EE+SN` | Planck 2018 baseline + Pantheon SN data | 2.19 |
| `Planck2018EE+BAO+SN` | Planck 2018 baseline + BAO + Pantheon SN | 2.20 |

When using a parameter set, all cosmological parameters (h, Omega_m, Omega_b, n_s, A_s, etc.) are automatically loaded. Individual parameters can still be overridden by specifying them explicitly in the configuration file.

Instead of parameter sets, it is of course always possible to set each parameter individually, set `ParameterSet = none` in this case.

| key  |  description | type |
| ---------- | ------------ | ---- |
| Omega_m | The total matter density parameter (now) | real |
| Omega_L | The cosmological constant density parameter (now) | real |
| Omega_b | The baryon density parameter (now) | real |
| H0 | The Hubble constant (now), in km/s/Mpc | real |
| sigma_8 | Normalization of the power spectrum | real |
| A_s | Normalization of the power spectrum (alternative to `sigma_8` when using CLASS) | real |
| n_s | Power law index of the density perturbation spectrum after inflation | real |
| k_p | Pivot scale | real |
| w_0 | Dark energy equation of state parameter | real |
| w_a | Dark energy time-dependent equation of state parameter | real |
| fnl | Primordial non-Gaussianity parameter (local-type fNL). Sets amplitude of quadratic correction to Gaussian potential. Default: 0.0 | real |
| gnl | Primordial non-Gaussianity parameter (local-type gNL). Sets amplitude of cubic correction to Gaussian potential. Default: 0.0 | real |
| N_ur | number of ultra-relativistic (massless) neutrinos | real |
| m_nu1 | mass of first neutrino species [eV] | real |
| m_nu2 | mass of second neutrino species [eV] | real |
| m_nu3 | mass of third neutrino species [eV] | real |
| Tcmb | CMB temperature today | real |
| YHe |Helium abundance. This is used to compute the initial gas temperature if baryons are present. (Will only be used if the simulation code supports reading temperature fields). Optional. Default value: 0.248. | real |
| gamma | Adiabatic exponent. This is used to compute the initial gas temperature if baryons are present. (Will only be used if the simulation code supports reading temperature fields). Optional. Default value: 5/3 | real |



For parameter 'transfer', which controls the transfer function to be used, there are various options, with different additional parameters that need to be set. MUSIC comes with the following default plug-ins:

- `CLASS` (recommended!) - this uses a direct interface to the CLASS code so that no transfer function file needs to be supplied. It requires that CLASS was cloned as a git submodule and is compiled in (see compilation documentation).

- `eisenstein` - for the Eisenstein & Hu (..) fit for the CDM transfer function with baryon features

- `CAMB_file` - for CAMB (...) output transfer functions (tabulated). The filename of the additional option 'transfer_file=...' has to indicate the file from which the tabulated transfer function shall be read.


Additional (non-standard, and by default disabled) options:

| key  |  description | type |
| ---------- | ------------ | ---- |
| LSS_aniso_lx,ly,lz | Option to generate ICs for anisotropic simulations (works up to 2LPT), as used in [Stucker et al. 2020](https://arxiv.org/abs/2003.06427) | real |


## The [random] Section

| key  |  description | type |
| ---------- | ------------ | ---- |
| generator | Random number generator module, can be `MUSIC1`, `NGENIC`, or `PANPHASIA` currently  | string |
| ConstraintFieldFile | Can specify an HDF5 file from which white noise will be read | string |
| ConstraintFieldName | HDF5 dataset name of the field containing the noise | string |

For parameter 'generator', which controls the transfer function to be used, there are various options, with different additional parameters that need to be set. MUSIC comes with the following default plug-ins:

- `MUSIC1` - The MUSIC1 multi-scale random number generator is provided for convenience. Warning: MUSIC1 generator is not MPI parallel (yet) (memory is needed for full field on each task). Specify seeds as before, i.e. e.g. `seed[7] = 12345`, `seed[8] = 23456`, ...

- `NGENIC` - NGenIC compatible random number generator module compatible with [V. Springel's original code](https://www.h-its.org/2014/11/05/ngenic-code/) as well as the [2LPT code by Pueblas&Scoccmiarro](https://cosmo.nyu.edu/roman/2LPT/). You need to specify one single seed as e.g. `seed = 1234`.

- `PANPHASIA` - The PANPHASIA generator uses a plugin based on original code by A. Jenkins. Warning: Before using this module, please make sure you read and agree to the distinct license requirements by registering on the website http://icc.dur.ac.uk/Panphasia.php . Requires specification of a descriptor, e.g. `descriptor = [Panph1,L10,(800,224,576),S9,CH1564365824,MXXL]`
  - `PanphasiaMinRootResolution` - Requires the white noise realisation to be made at least at that resolution (default is 512) | int


## The [output] Section
Output in MUSIC is performed using output plug-ins. The parameters that are given in this section will be parsed by each plugin itself. Therefore the specific parameters available depend on the output plug-in chosen. However, all output-plugins are required to work in a minimal setting, when no options are given besides a filename. Then:

| key  |  description | type |
| ---------- | ------------ | ---- |
| format  | "the string identifier that selects the plug-in. Standard plug-ins are `generic`, `gadget2`, `gadget_hdf5`, `SWIFT`, `AREPO`, `grafic2` (for RAMSES e.g.) and `genericio` (for HACC). | string |
| filename | name and path of the file (or directory - depending on the plug-in) where the output data will be stored | string |

## The [execution] Section 
| key  |  description | type |
| ---------- | ------------ | ---- |
| NumThreads | number of threads (per task) to use | int |