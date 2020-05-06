# Suggested agenda

- Individual/group updates
- Milestones
- Coordinate system abstraction [#150](https://github.com/lanl/parthenon/pull/150)
- Quick run-through of outstanding non-WIP pull request reviews

## Athena milestone(s)

Target: Magnetized AGN feedback on energy deposition in the ICM on GPUs

Requires:
- AMR on Cartesian coordinates
  - Cuda streams (Parthenon)
  - Parallel execution of tasks (Parthenon)
  - Flux correction (Parthenon)
- Magnetic fields (application)
  - Face fields (Parthenon)
  - Edges (Parthenon)
- AGN prescription (application)
  - Feedback abstraction in Parthenon?
- Support simulation restarts (Parthenon)
- Adiabatic EOS (application)
- Static grav. potential/acceleration field (application)
- Cooling (application)
- Passive scalars (application)

### Steps towards first milestone
(all steps include performance tuning and profiling)
1. Hydro on static grid on a single GPU (using a single Meshblock covering the entire Mesh)
2. as above plus MPI (using multiple MeshBlocks for the Mesh and one MeshBlock per GPU and process, i.e., make boundary comm work with GPUs)
3. as above but with multiple MeshBlocks per GPU/process (i.e., make task management and overlapping Cuda streams work)
4. as above but with AMR
5. add MHD (effectively redo 1.-4. but with Faces and Edges)

## LANL Milestones

Target: ICF problem with hydro, gray-rad diffusion, simple burn, on a 3D cartesian mesh with AMR.

Requires:
- AMR on Cartesian coordinates
  - Cuda streams (Parthenon)
  - Parallel execution of tasks (Parthenon)
- Multi-Material Hydro
  - Sparse data (Parthenon)
- Global Solve
  - Some form of bulk-synchronous tasks (Parthenon)

Target: Integration with legacy code
- Bulk Synchronous Task Integration
  - Some form of bulk-synchronous tasks (Parthenon)