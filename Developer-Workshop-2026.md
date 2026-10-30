[parthenon_workshop_agenda_2026-4.pdf](https://github.com/user-attachments/files/33966283/parthenon_workshop_agenda_2026-4.pdf)

[zoom link](https://lanl.zoomgov.com/j/1654879312?pwd=c7LjfeS80kEaHYLbKrVbZl2yS8ekOF.1)

Outbrief from the workshop summarized
=======================================

Summary of meeting goals/outcomes
-----------------------------------

- As far as writing a hydro code, we’re not perfect, but in a good place. Some house-keeping to do as far as performance:
  - Solvers
  - Scaling
  - Do we expand the reach of parthenon-native solvers to do AMG? (No?)
  - Do we think about writing an interface to Hypre?
  - Bag of tricks for GMG?
- Performance book-keeping/optimization
  - Bug fixes
  - Load balancing
  - Should keep all architectures in mind still. Performance portability.
  - Leverage heterogeneous hardware better 
  - CPU + GPU both together
  - Mixed precision
- Now work is pushing research frontier such as
  - Tensors
  - More sophisticated solvers
- …And pushing to “production”
  - Workflow things such as python/diagnostics

High priority fixes/refactors
------------------------------
- load balancing/internal instrumentation
- Remeshing needs to properly fill ghost ahead of prolongation/restrict for vars that are indep/forceremesh comm but not fill ghost, so there’s enough data
- Boundary buffer packing/unpacking kernels need to be optimized
- Skip coordinate transformations when unneeded
- Check whether or not sparse work needs to be done

- Boundary comms fixes/optimizations
  - Fixing bug in boundary communication, where we don’t do post-comms prolongation/restriction of corners
  - Should think more carefully about only communicating what we need to communicate
  - On uniform mesh, no real need to communicate edges/nodes
    - Metadata
    - Template parameter for boundary types

Medium priority fix/refactor
-----------------------------
- Refactor remeshing code
- Cached coordinates in parthenon (Geometry)
- Delete single-meshblock par_for

High priority to achieve scientific goals
-------------------------------------------
- Inline vis/diagnostics
- Python bindings
- Performance monitoring/baseline
- Automated monitoring of 
    - parthenon
    - provide monitoring for downstreams
- Best practices document
- Comparison to AMReX?
- Transmitting polar boundary conditions (Cora + Luke)
- More sophisticated meshing (Octopatch)

Wishlist items/nice-to-haves
-------------------------------
- Packages refactor (Jonah + Adam to discuss how to wrap in pgens)
- Kill App Inputs 
- True mixed precision
- Warning free compilation (Almost done by Ian)
- A thoughtful comparison against AMReX? An AMR community comparison?
- Formalize interface/public headers
- Clean up/remove things that we don’t need?
- Clean up unused par_for functionality
- More effectively leverage heterogeneous architectures
- Revisiting recent Kokkos interface updates/features
- Revisiting other external libraries
    - Kokkos kernels
    - Kokkos MPI
    - Boba
    - More modern MPI features
      - Signaling from kernels
- Compute in…
  - Memory
  - Network

In progress
---------------
- Particles tied to meshdata
- Clean up particle boundary comms
- Maybe some particle jumping functionality?
- Remove legacy packs
- Refactor flux interface
- Units (Pedro)
- Generalized Stokes
- Async I/O
- OpenPMD in riot
- Build caching with CCache
- Tensor trains

Done
-------
- Single precision (Thanks Carolyn)
- Coalesced comms + Multigrid
- Downstream testing

Administrivia
---------------
- Change official regular sync to 1.5h
- Dump this document into wiki (Jonah) and try to make a habit to return to it regularly
- Aim to have dedicated Parthenon time more frequently
  - In 6 months attempt a hybrid hackathon of some length… maybe 2.5 days
- Some locations for the next in-person thing in a year or two:
  - Flatirons in NY (To contact Brandon)
  - Hamburg

