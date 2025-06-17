### Time and place

- 16-20 Jun in Ann Arbor, MI
- Start at 9am
- 4th floor conference room of 3520 Green Ct.

### Links
- potentially to a shared live document?
- potentially to downstream code presentations?

## Tentative schedule
- Monday morning talks, 15 mins each
  - Brandon Barker: Phoebus
  - Oleksii Beznosov: Parthenon-PIC
  - Adam Dempsey: Assail and Artemis
  - Josh Dolence: Riot
  - Philipp Grete: AthenaPK
  - Ben Prather: KHARMA
  - Adam Reyes: Flash + Parthenon
  - Ryan Wollaeger: Jaybenne
- Monday afternoon, planning session for the rest of the week
- Tuesday morning talks, 30 mins each
  - Alex Gorodetsky: Tensors
  - Jonah Miller: singularity suite of codes
  - Venkat Raman: TBD
  - Luke Roberts: New Parthenon features
  - Jim Stone: Block AMR future directions
- Tuesday afternoon, hacking
- Remaining time: hacking

### Potential topics

In no particular order with no particular priority.

Extracted from past meeting notes, discussion, last dev meeting agenda, issues, etc.

Please add/edit as needed (also during the week).

- State of the union
- Next "big" features/improvements
  - `Params` <-> `pinput` <-> plus info from where parameters came from
  - Upstream support for non-cart coordinates (and caching coord data)
  - Cleanup example directory
    - need to update/document examples, benchmarks
    - move some examples to regression tests
    - highlight features of each examples
  - Update parthenon-hydro
  - Enroll/reporting various timestep constraints (per package) -> vector
  - Add capability to redo a timestep (might need to move calculation of dt out of `Step()`)
  - Consistency of calculating `dt` for AMR sims (no update after load balancing)
  - Mesh refinement strategies (other than 2x2x2) <-> Frankenblocks
  - CMake presets instead of machine files (or use shell scripts) or keep as is
  - Report/estimate memory usage requirements
  - Particles load balancing/AMR
  - Autotuning of kernels [#1200](https://github.com/parthenon-hpc-lab/parthenon/issues/1200)
    - evaluate different abstraction to handle (hierarchical) parallelism that works for small and large number of blocks
  - New par dispatch machinery
  - Code manifest [#1227](https://github.com/parthenon-hpc-lab/parthenon/issues/1227)
  - Derived/virtual field registry [#1228](https://github.com/parthenon-hpc-lab/parthenon/issues/1228)
  - standardized format for input files
  - Un`Real` fields
  - `Mesh` variables
  - buffer communications (performance, packing, ...)
  - performance regression tests
  - integrated performance monitoring [#1180](https://github.com/parthenon-hpc-lab/parthenon/issues/1180)
  - get rid or warnings
  - single/mixed precision
  - Tensors/linear algebra
  - load balancing/timers
  - upstream support for multi-patch
  - remove legacy packs/maybe wrap sparse packs
  - Threading for tasks
  - in situ vis
  - adaptive timestepping
  - ...
- Open issues and PRs
  - Coalesced buffer comm [#1192](https://github.com/parthenon-hpc-lab/parthenon/pull/1192)
  - Unified `par_dispatch` [#1142](https://github.com/parthenon-hpc-lab/parthenon/pull/1142)
  - ...
- Documentation
  - Overall reorg/cleanup
  - Tutorial/intro
  - Best pratices/performance hints
  - FAQ
- Administrative
  - future meeting time
  - Github cleanup (issues, PRs, branches)
  - Logo
  - Update of outreach/impact [here](https://github.com/parthenon-hpc-lab/parthenon/wiki/Meetings,-Publications,-and-Presentations)


### List of participants

Please add yourself to the list.

1. Josh Dolence (LANL)
1. Forrest Glines (Nvidia)
1. Philipp Grete (Hamburg Observatory)
1. Jonah Miller (LANL)
1. Patrick Mullen (LANL)
1. Brian O'Shea (MSU)
1. Ben Prather (LANL)
1. Luke Roberts (LANL)
1. Jim Stone (IAS)
1. Carolyn Wendeln (MSU)
1. ...

# Ideas for rest of week

## The big list

- Load balancing
  - Cost function
  - Swarm load balancing
- small meshblock performance
- big meshblock performance/hierarchical parallelism
- Params/Pinput/TOML/Auto-capturing inputs for documentation
- Swarm AMR
- Number of packs per rank
- Synchronize coordinates implementations
- Expose type-based variable macros
- Clean up examples and regression tests
- Improve documentation, and/or make a tutorial
- Pack interfaces
- Problem generators refactor
- Upstreaming features:
  - Update utilities for CT
  - High-order utilities
  - Additional indexing utilities
  - Clean up type-based variable naming to better intermix sparse and tensor indices
  - Remeshing on load
    - Two mesh objects
  - RKL2/IMEX
- CI:
  - more automated checks
  - downstream code tests
  - performance benchmarking
  - ParameterInput auto doc building
  - clang tidy
- Warning free compilation
- Are we happy with our current IO and vis toolchain?
  - how much more could/should parthenon own in vis world
  - Adam's compilable inputs
  - Ray tracing
  - slices
  - OpenPMD/Adios2
- Code-sharing database
- Timestep related stuff
  - Fix setting the timestep
  - Two dts -> 1 dt
  - Different packages report dt automatically
    - Report which package is controlling the timestep
    - Report cell that controls the timestep
  - Trial and restart timestep
- Boundary conditions
  - Spherical-polar meshblock connectivity/transmitting boundaries
  - shearing boxes
  - forest boundaries
- Combine reductions across reduction calls
- More realistic benchmarking
  - More benchmarks in CI like our real codes
  - Parthenon-VIBE needs to be updated
- User-defined domain decomposition
- Single/mixed precision
- Frankenblocks
- Autotuning of kernels
- LOGO
- Additional data types for fields?
  - refactor which things are templated on underlying variable type
- Downstream help 

## Things we're going to actually do 
- Unified par dispatch
- Remove legacy packs
- Embedded performance monitoring/timeouts
- OpenPMD/Adios2

## Things we're aspiring to do
- Coalesced comms
- Load balancing
- Swarm AMR
- 1 Tensor timestep on one block

## Things to discuss but not do
- HPSF
- Tensors

## Things we're just tabling
- Julia bindings?
- Local timestepping