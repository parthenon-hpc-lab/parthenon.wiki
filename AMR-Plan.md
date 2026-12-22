# Virtual blocks: refinement smaller than a MeshBlock
 
Implementation plan for Parthenon, built on PR 1509 (remesh through the boundary communication infrastructure).
 
**Base.** Branch from `lroberts36/remesh-tasks-rebased`, PR 1509, at `0f03d5e1b`. Stage 2 also needs PR 1510 (`lroberts36/coupling-port`, read at `8b1c930a0`). Search for function names if lines have moved.
 
**How sure this is.** The descriptions of existing code come from reading both PRs. The virtual-block bookkeeping (sections 4.1, 4.2 and 4.5 to 4.7) was tested in a small program linked against the PR's own `Forest` and `MeshLayoutOverlap` code; section 7.1 has the results. Everything else is a design that has not been compiled. Where the code contradicts this plan, trust the code, and say so before working around it.
 
---
 
## 1. Goal
 
Today a leaf of the forest is a `MeshBlock`. Make the leaf a smaller **virtual block**, and combine virtual blocks into **real blocks**, which hold the data and run the kernels. Virtual blocks find neighbours exactly as blocks do now. When they are combined, interfaces between two virtual blocks in the same real block are covered and disappear. Only uncovered interfaces are communicated, and edges and corners that a sibling already receives are dropped.
 
| Term | Meaning |
|---|---|
| virtual block | a leaf of the forest; the unit of refinement, ownership and neighbour finding |
| real block | a `MeshBlock`: `k` virtual-block positions per side |
| `b`, `u` | width of a real and a virtual block in cells |
| `k = b/u` | a power of two, `k = 2^m`; `k = 1` is today's code |
| active cell | a cell of a virtual block that exists as a leaf; it owns the solution |
| inactive cell | a cell at a position with no leaf: a ghost of a nearby virtual block, or unused |
| origin | the `LogicalLocation` of the lower-left virtual-block position of a real block |
| lattice | placement where every origin is a multiple of `k` in each direction |
 
### Decisions already made. Do not reopen them.
 
1. **All `k` at once**, set at run time. No special case for `k = 2`.
2. **The forest's algorithms do not change.** Its locations now mean virtual blocks. Nesting is enforced exactly as now.
3. **Channels connect virtual blocks.** Neighbour lists, channel keys and MPI tags use virtual gids.
4. **Redundant edges and corners are not sent** (section 4.6).
5. **A real block is identified by its origin.**
6. **Design for any placement of real blocks, implement only the lattice.**
7. **No multigrid first (stage 1), then multigrid (stage 2).**
 
### Out of scope
 
Free placement, merging the remaining buffers, swarms with `k > 1`, and changes to `nghost`.
 
---
 
## 2. Rules for this work
 
- **`k = 1` must stay bitwise identical after every step.** Compare full outputs with the baseline from step 1.0, on 1 rank and on several. If a step cannot meet this, stop and explain.
- **Test `k` = 1, 2, 4 and 8 in every step**, not at the end.
- **Fail loudly.** Anything not yet supported with `k > 1` gets a `PARTHENON_REQUIRE` in the `Mesh` constructor. Remove it only in the step that adds the support.
- **Only the real-block map (section 4.2) may assume the lattice.** No `GetParent(m)` or `l % k` elsewhere.
- **Small, stacked PRs.** Each numbered step is meant to be one reviewable PR on top of 1509. PR 1509 already changes 43 files. Step 1.1 does nothing at `k = 1`, so it could move into 1509 if the owner prefers.
- **Repository rules** (`CONTRIBUTING.md`): mark files with `// This file was made in part with generative AI`, disclose the use in the PR, update `CHANGELOG.md` and the docs, run `pre-commit run --all-files`, and include the plan in the PR (existing plans are in `dev/plan_histories`).
- **Ask the owner before** changing a public callback signature, an output format that existing tools read, or anything that alters `k = 1` results.
 
### State of the branches
 
- PR 1509 conflicts with current `develop` (`042ad53`) in 8 files, mostly under `src/bvals/comms`, `src/mesh` and `src/utils`. Ask the owner whether to wait for that rebase.
- PR 1510 conflicts with 1509 in `CHANGELOG.md` and `mesh-amr_loadbalance.cpp`. 1510 adds a grid argument to the `ProResInfo` creators, and 1509 rewrote the code that calls them.
- **1D and 2D need commit `1b2a409d1` from PR 1510.** Without it, `HyperRectangular` makes every root block its own tree, so a tree would hold a single virtual block. It cherry-picks cleanly onto 1509. It changes the tree layout, so apply it before taking the baseline.
 
---
 
## 3. Where things are
 
| Topic | File |
|---|---|
| Refine, derefine, neighbours, gids | `src/mesh/forest/tree.cpp`, `forest.cpp` |
| Old and new layouts and how they overlap | `src/mesh/mesh_layout.hpp`, `mesh_layout.cpp` (new in 1509) |
| Remesh channels and task list, load balance, tree update | `src/mesh/mesh-amr_loadbalance.cpp` |
| Block list, block domains, static refinement, checks | `src/mesh/mesh.cpp` |
| Neighbour lists, ownership, GMG block lists | `src/mesh/mesh-gmg.cpp`, `src/mesh/forest/block_ownership.cpp` |
| Index ranges of buffers | `src/bvals/comms/calc_indices.hpp` |
| Buffer, restriction and prolongation descriptions | `src/bvals/comms/bnd_info.cpp` |
| Channel keys and tags | `src/bvals/comms/bvals_utils.hpp`, `tag_map.cpp` |
| Buffer allocation | `src/bvals/comms/build_boundary_buffers.cpp` |
| Loop over boundaries | `src/utils/loop_utils.hpp` (`ForEachBoundary`) |
| Refinement criteria and flags | `src/amr_criteria/refinement_package.cpp`, `src/mesh/mesh_refinement.cpp` |
| Block properties on device | `src/pack/sparse_pack/sparse_pack_base.cpp` |
| Solver kernels, multigrid, smoothers | `src/solvers/solver_utils.hpp`, `mg_solver.hpp`, `internal_prolongation.hpp`, `smoothers.hpp` (new in 1510) |
 
---
 
## 4. Design
 
### 4.1 Two sets of gids
 
The forest already numbers its leaves, and these numbers become the **virtual gids**. Real blocks get their own **real gids**.
 
| Indexed by virtual gid | Indexed by real gid |
|---|---|
| `forest.GetGid`, `GetLeafGid` | `pmb->gid`, `block_list`, `FindMeshBlock` |
| `loclist`, `ranklist`, `MeshLayout`, `MeshLayoutOverlap` | `nbtotal`, `nslist`, `nblist`, load balancing |
| `NeighborBlock::gid`, channel keys, MPI tags | `SparsePack::GetGID`, `DataCollection` keys, output |
 
A virtual block's rank is the rank of its real block. `SetMeshBlockNeighbors` can then keep using `ranklist[GetLeafGid(...)]`, and `MeshLayoutOverlap` works unchanged. It needs forest order and at most one level of change per leaf, and both still hold.
 
**Audit every use of `gid`, `loclist`, `ranklist` and `nbtotal`** and decide which kind it is. At `k = 1` the two agree, so mistakes are invisible there. In debug builds, consider giving the two kinds different C++ types.
 
`LogicalLocation::level()` is always a virtual-block level. A real block's `loc` is its origin, so existing comparisons such as `nb.loc.level() < pmb->loc.level()` stay correct. Every tree must be refined at least `m` levels, so that a real block fits inside it.
 
### 4.2 The real-block map
 
Put this next to `MeshLayout`. Build it from the virtual layout on every rank at each remesh.
 
```cpp
struct RealBlockSlot {
  int gid;                    // real gid
  std::array<int, 3> offset;  // position in the real block, in virtual blocks
};
 
class RealBlockMap {
 public:
  RealBlockSlot Slot(int virtual_gid) const;
  const LogicalLocation &Origin(int real_gid) const;
  const std::vector<int> &VirtualGids(int real_gid) const;  // in forest order
  int RealGid(const LogicalLocation &origin) const;         // -1 if absent
  int NumBlocks() const;
};
```
 
- **Lattice rule**, in one function: `origin.l(d) = loc.l(d) - loc.l(d) % k`, on the same tree and level. Free placement later replaces only this.
- **Offset**, for any placement: `loc.l(d) - origin.l(d)`.
- **Order:** sort the distinct origins with the existing `operator<`. A coarse real block and a finer one at the same corner have equal Morton numbers, so the coarser sorts first. At `k = 1` this is today's order.
- **An origin is a label.** There may be no leaf there. Never look it up in the forest.
 
### 4.3 Geometry and boundary flags of a real block
 
Build the forest with the virtual-block size. `Tree::GetBlockDomain(loc)` then returns the domain of one virtual block. A real block needs its own version:
 
- lower bounds from the origin;
- upper bounds from the position `k - 1` further along in each non-symmetric direction;
- `nx = b`, divided by `2^block_coarsenings`;
- lower boundary flags from the origin, upper ones from the far position.
 
### 4.4 What an exchange does
 
Each virtual block fills the `nghost`-wide shell around itself. Where the neighbouring position in the same real block is inactive, that shell lies in the real block's interior. Proper nesting keeps every neighbour within one level, so the same-level, restriction and prolongation paths are enough for any `k`.
 
**Minimum size: `u >= 2 * nghost`** on a multilevel mesh. `CalcIndices` forms `extra_zones - interior_offset`, which is `u/2 - nghost` and must not be negative.
 
### 4.5 Combining neighbour lists
 
A real block's neighbour list is the lists of its virtual blocks joined together, minus the covered interfaces. Each entry must say which virtual block it belongs to. Add to `NeighborBlock`:
 
```cpp
int my_gid;                      // virtual gid of the virtual block on this side
LogicalLocation my_loc;
std::array<int, 3> my_offset;    // its position in this real block
block_ownership_t my_ownership;
```
 
`gid`, `loc`, `origin_loc`, `block_size` and `ownership` describe the virtual block on the other side. The neighbour's position in its own real block is not needed, because each side computes only its own indices.
 
**An interface is covered when** the neighbour is on the same level, is in the same real block, and `my_offset + offsets` lies in `[0, k)` in every direction. Being in the same real block is not enough: on a periodic mesh a real block can neighbour itself across the domain boundary, and that must be exchanged.
 
**Covered interfaces still need restriction.** Prolongation next to a coarser neighbour reads the coarse buffer in these strips. If any virtual block of a real block has a coarser neighbour, keep the real block's covered interfaces in a second list and register them as restriction regions only. The caches are sized one region per buffer in `RebuildBufferCache`, so allow extra regions.
 
### 4.6 Dropping redundant edges and corners
 
Say virtual block A needs the ghosts across an edge or corner at offset `o`. If a sibling B in the same real block touches the same position, B already receives a larger region there that contains A's. A's transfer is then redundant.
 
**Rule.** Let `o` have two or three non-zero components. Drop the transfer into A if, for any proper non-empty subset of those components, the position `my_offset + (those components of o)` is inside the real block and holds an active virtual block on the same grid. An edge has 2 positions to test, a corner has 6. Faces are never dropped.
 
- **It does not depend on the neighbour's level.** The same rule covers same-level, coarser and finer neighbours.
- **It has a direction.** Whether data into A is redundant depends on A's siblings, not the neighbour's. Data may still be needed the other way. In the tests below, 1 to 23% of channels are needed in one direction only.
- **Both sides must agree.** The sender has to test the receiver's siblings. Every rank has the forest and the real-block map, so this needs no communication.
 
**Implementation**
- Work out two flags per entry in `SetMeshBlockNeighbors`, where the map is at hand: `send_needed` tests the neighbour's siblings, and `receive_needed` tests this side's.
- `ForEachBoundary` skips entries by flag. It needs a direction, because `BoundaryType::any` is used for both sending and receiving. `CheckSendBufferCacheForRebuild`, `CheckReceiveBufferCacheForRebuild` and `RebuildBufferCache` already have a `SENDER` template argument. `InitializeBufferCache` does not, and the loops in `build_boundary_buffers.cpp` handle both directions at once.
- **The restriction is still needed.** Dropped strips next to a coarser neighbour must reach the coarse buffer. The larger strip of the sibling does this, provided the sibling restricts too. So decide "has a coarser neighbour" for the whole real block, as `ProResInfo::GetSet` does today.
- Apply the rule to ghost exchange only: `any`, `local`, `nonlocal` and `gmg_same`. Do not apply it to flux correction or remesh channels.
 
**Effect**, relative to today's octree of 32³ blocks. *All* sends every uncovered interface, *kept* applies the rule, and *unique* counts each ghost cell once:
 
| Feature | `b` | `k` | buffers, all | buffers, kept | cells, all | cells, kept | cells, unique |
|---|---|---|---|---|---|---|---|
| Shell, R = 256 | 32 | 2 | 2.93 | 1.42 | 0.60 | 0.49 | 0.47 |
| | 32 | 4 | 9.52 | 3.28 | 0.60 | 0.38 | 0.33 |
| | 32 | 8 | 32.38 | 9.53 | 0.87 | 0.38 | 0.26 |
| | 64 | 4 | 2.04 | 0.76 | 0.36 | 0.28 | 0.26 |
| | 64 | 8 | 6.43 | 2.14 | 0.38 | 0.23 | 0.19 |
| Point | 32 | 4 | 5.99 | 1.40 | 0.37 | 0.21 | 0.20 |
| | 64 | 4 | 1.05 | 0.37 | 0.18 | 0.14 | 0.13 |
 
### 4.7 Channel identity
 
**The key types do not change.** A channel is `(sender gid, receiver gid, variable, offset, other)`. With virtual gids it is unique at any `k`, for the same reason as today.
 
What must change is where this side's gid comes from. These places use `pmb->gid` and need `nb.my_gid`, or two virtual blocks in one real block would claim the same channel:
 
- `SendKey`, `ReceiveKey` and `gmg_self_comm` in `bvals_utils.hpp`;
- `TagMap::AddMeshDataToMap` and `GetTag` (`MakeChannelPair` and `AddBlockToMap` already take a gid);
- `same_to_same` in the `BndInfo` constructor;
- the empty-buffer test in `BuildBoundaryBufferSubset`;
- the `BlockInfo` constructors and `ReverseNeighbor`.
 
For scale: in the 3D example of section 7.1 with `n = 4` and `k = 4`, using real gids would duplicate 1,488 of 3,576 channels. With virtual gids there are none.
 
Coalescing works as it does now, so the number of MPI messages is still set by which ranks touch. Warn if `k > 1` on several ranks without `do_coalesced_comms` or `do_coalesced_remesh_comms`.
 
### 4.8 Index ranges
 
In `CalcIndices`:
 
1. Build `BlockInfo` from the entry: `my_loc`, the virtual-block size, `my_ownership`.
2. Compute `s` and `e` as now. The `l(dir) % 2` logic is right as it stands with virtual locations.
3. Shift both by the virtual block's position, **before** `lcoord_trans.Transform`, because that transform flips indices using the size of the whole array:
 
```cpp
const bool coarse_space = prores || nb_is_coarser;
for (int dir = 0; dir < 3; ++dir) {
  int shift = nb.my_offset[dir] * virtual_nx[dir];
  if (is_fine_field) shift *= 2;
  if (coarse_space) shift /= 2;
  s[dir] += shift;
  e[dir] += shift;
}
```
 
PR 1509 sizes buffers exactly from these index ranges, so buffer sizes follow without further work.
 
**Carry the unit size with each entry** instead of reading a global `u`. A whole real block can then also be one unit, which stage 2 needs on uniform grids.
 
### 4.9 Activity mask
 
- **Host:** the virtual gids of each real block, from the map.
- **Device:** append mask words to `block_props_` in `SparsePack` and add `pack.IsActive(b, k, j, i)`. Also provide a compact list of `(block, virtual block)` pairs, so that expensive physics can loop over active cells only.
- **Stale caches:** a real block can survive a remesh while its virtual blocks change. Check that packs cached at `MeshBlockData` level are rebuilt.
- **Per-offset properties have no single answer for `k > 1`**, because one face of a real block can touch several levels. This covers `GetLevel` with a non-zero offset, `IsOwned`, and `IsSameLevelNeighbor` from 1510. Add versions per virtual block, and make the old ones fail for `k > 1`. `GetLevel(b, 0, 0, 0)` and `IsPhysicalBoundary` are unaffected.
 
### 4.10 Unused cells
 
Cells that are neither active nor in a shell are never filled by the exchange, but a kernel over the whole real block still visits them.
 
- **Proposed default:** just before `SetBounds` writes the shells, fill every inactive cell, including the real block's own ghost zones, from the nearest active cell. The shells are then overwritten with correct data.
- **After a remesh,** do the same for all independent fields.
- **Run-time options:** `nearest`, `nan` (to test masked kernels) and `none`.
 
---
 
## 5. Stage 1: no multigrid
 
Guards to add in step 1.2 for `k > 1`: no multigrid, no swarms, no adaptive refinement (until 1.8), no face, edge or node fields (until 1.9), no restart (until 1.10).
 
### 1.0 Baseline
 
- Start from PR 1509 with `1b2a409d1` cherry-picked. Build with and without MPI. Run `ctest -LE performance`.
- Save outputs of the advection, sparse advection, fine advection and `poisson_gmg` tests, on 1 and 4 ranks.
 
### 1.1 Virtual identity in neighbour entries
 
A refactor that changes nothing at `k = 1`.
 
**Change:** add the fields of section 4.5, fill them with the block's own values everywhere entries are made (`SetMeshBlockNeighbors`, `SetGMGNeighbors`, `SetRemeshNeighbors_`), and use them in the places listed in section 4.7 and in `CalcIndices`, with zero offset.
 
**Test:** bitwise identical, with identical tags and message counts.
 
### 1.2 Virtual forest and real-block map
 
**Change**
- Add an input parameter for `k`, default 1. Suggested name: `parthenon/mesh/virtual_blocks_per_side`. Require a power of two; `b % k == 0` in non-symmetric directions; `u` even; and `u >= 2 * nghost` if multilevel.
- Build the forest with the virtual-block size.
- `Forest::Make2D` creates its trees at level 0. Create them at level `m`, and set `root_level = m`.
- `DoStaticRefinement`: compute `nrbx` with the virtual-block size.
- Implement `RealBlockMap` and split the gid uses (section 4.1). `BuildBlockList` and the restart constructor both assume one leaf per block.
 
**Test:** the counts in section 7.1. Slots and origins round-trip. Every virtual block has one slot.
 
### 1.3 Geometry of real blocks
 
**Change:** section 4.3, in `SetBlockSizeAndBoundaries`. Keep `Mesh::GetBlockSize` at the virtual level, since the `NeighborBlock` constructor calls it.
 
**Test:** cell coordinates match the same mesh built from `u`-wide blocks at `k = 1`. All six boundary flags are right.
 
### 1.4 Ghost exchange
 
**Change**
- `SetMeshBlockNeighbors`: loop over the virtual blocks of each real block, join their lists, and move covered interfaces to the second list.
- The offset shift of section 4.8 and the extra restriction regions of section 4.5.
- The flags of section 4.6, and a direction in `ForEachBoundary`. Do this as a second PR after the exchange test passes without it, with a switch to turn it off.
- Ownership makes a `FindNeighbors` call for every neighbour of every virtual block. Cache the results by location during the loop.
 
**Test**
- Extend `test_reverse_neighbor.cpp` to `k > 1`, including trees with different orientations.
- **Exchange test:** set all cells to NaN, fill active cells with a linear function of position, exchange, and check every shell cell. Cover 1D, 2D and 3D; same, coarser and finer neighbours; periodic and physical boundaries; `Fine` fields; and 1 and several ranks.
- The number of buffers matches section 7.1: the uncovered count without dropping, the kept count with it.
- Ghost cells are bitwise identical with and without dropping.
- Same results with coalesced communication on and off.
 
### 1.5 Flux correction
 
**Change:** coarse-fine interfaces can now lie inside the coarse real block. `ForEachBoundary`, `GetFluxCorrectionElements` and `CalcIndices` should handle them once entries describe virtual blocks. Confirm that `CalcIndices` with `Flux` set picks the interior face.
 
**Test:** advection on a statically refined mesh whose coarse-fine interface runs through real blocks. The total over active cells is conserved to round-off.
 
### 1.6 Mask, reductions and unused cells
 
**Change**
- Sections 4.9 and 4.10.
- Mask history sums, histograms, the timestep estimates in the examples, and the reductions in `solver_utils.hpp`.
- `IsOwnedElement<CC>` returns `true` for every cell. It must consult the mask, and so must `OwnedElementCount`.
- Values in unused cells must not keep a sparse variable allocated.
- Document what downstream codes must mask: sums, minima, maxima and timestep estimates.
 
**Test:** the volume of the active cells equals the domain volume. For a package whose kernels are all masked, `nan` and `nearest` give the same active cells.
 
### 1.7 Refinement flags per virtual block
 
**Change**
- Tags become `(real block, virtual block)`. The built-in criteria reduce over each virtual block's own cells.
- `refine_flag_` and `deref_count_` become per virtual block.
- **Existing callbacks keep working:** a block-level tag applies to all virtual blocks of that real block. Add a new optional callback for tags per virtual block. Warn once if a package gives only block-level tags with `k > 1`, since that gives up most of the saving.
- `UpdateMeshBlockTree` gathers locations of virtual blocks. Its search for complete sibling groups expects siblings to be contiguous, so sort `lderef` with `operator<` first.
- `nnew` and `ndel` count virtual blocks. Take the number of real blocks from the map, not from `nbtotal + nnew - ndel`.
 
**Test:** the flags match those of `u`-wide blocks at `k = 1` for the same data.
 
### 1.8 Remesh
 
PR 1509 does most of this already. `MeshLayoutOverlap` relates old and new **virtual** layouts as it stands, and the remesh channels already pack every transfer into a buffer before unpacking.
 
**Change**
- `SetRemeshNeighbors_`: loop over the virtual blocks of each real block, and set `my_gid`, `my_loc` and `my_offset`. The rule that skips a virtual block staying on the same rank is still right.
- Create or move **real** blocks: reuse the old `MeshBlock` if a real block with the same origin was on this rank. `SameOldGid` answers this only for virtual blocks.
- Load balance over real blocks, then set each virtual block's rank from its real block.
- `build_prolongation_cache` passes a default `NeighborBlock()`, which means the whole block. Register one region per newly refined virtual block instead.
- **Trap: a missing dependency.** At `k = 1` a reused block takes no part in the remesh channels. For `k > 1` it can send some virtual blocks and receive others, and a new virtual block can land in the shell that a coarse-to-fine send still has to read. Today `set` does not depend on `send`. Make `set` wait until packing is done, including the restriction into the coarse buffer. In a test with random refinement, 357 of 3,967 reused real blocks were both source and destination, and in 170 of those the new data landed in such a shell.
- **Counters.** The derefinement count in the buffer metadata suits virtual blocks. In `SetRemeshCounters`, compare `nb.loc` with `nb.my_loc`. The count of a virtual block that is new in a **reused** real block must be reset to 0; at `k = 1` a new `MeshBlock` did this. `dealloc_count` belongs to the real block, so combine the received values, for example by taking the smallest.
- `newly_refined` holds virtual locations.
 
**Test**
- Extend `test_mesh_layout.cpp` to `k > 1`.
- Constant and linear fields survive repeated refinement and derefinement.
- The moving-feature test of section 7.2.
- Results do not depend on the number of ranks or on coalescing.
 
### 1.9 Face, edge and node fields
 
**Change:** check ownership per virtual block through `DetermineOwnership` and `GetIndexRangeMaskFromOwnership`. Check the second communication pass after a remesh (`mesh_internal_noncc`), internal prolongation, and the edge fluxes used for constrained transport.
 
**Test:** `k > 1` versions of the existing face-field tests, with and without dropping (section 4.6). The rule was tested only for cell-centred ghosts, so elements shared at the ends of an edge or face need care. A divergence-free field stays divergence-free over active cells through remeshes.
 
### 1.10 Output and restart
 
**Change**
- Write the origin, `k` and the mask of each real block. Leave files at `k = 1` unchanged.
- Restart adds every virtual block to the forest, then reads the data and the derefinement counts per virtual block.
- Teach `phdf.py` and `phdf_diff` to ignore inactive cells. Report which other readers (XDMF, openPMD, Ascent) draw overlapping cells, and guard them if necessary.
- `GetLegacyTreeLocation` now returns virtual locations. Check each writer that multiplies them by the block size, such as `parthenon_opmd.cpp`.
 
**Test:** restart is bitwise identical to an uninterrupted run.
 
### 1.11 Load balance, measurements and documentation
 
- Let the cost of a real block weight allocated and active cells separately. Keep one unit per real block as the default.
- Report real blocks, active cells, allocated cells, buffers and MPI messages.
- **Measure** remesh time, neighbour set-up time, and pack and unpack time per buffer, for `b = 32` with `k` = 1, 2, 4 and `b = 64` with `k` = 2, 4, 8.
- Document `k`, the mask, and what downstream packages must change.
 
**Stage 1 is done when** the tests in section 7 except 7.4 pass for `k` = 1, 2, 4 and 8, in 1D, 2D and 3D, on 1 and several ranks, on CPU and GPU.
 
---
 
## 6. Stage 2: geometric multigrid
 
Start from stage 1 merged with PR 1510.
 
### Ideas behind this stage
 
**Activity depends on the grid.** A virtual block refined to level `L + 1` is inactive on the leaf grid. On the two-level composite grid at level `L`, its position is an active interior part of the same real block.
 
| Grid | Active in a real block at level `L` |
|---|---|
| `leaf` | leaves |
| `two_level_composite` at `L` | leaves and internal nodes at `L` |
| `two_level_composite` at `L + 1` | leaves at `L`, as boundary data |
 
So look the mask up by **(grid, real block, virtual block)**.
 
**The tree part of the hierarchy stops at level `m`, not 0.** There, whole real blocks cover each tree exactly. Below it, coarsen inside blocks as now.
 
**Each neighbour list chooses its own unit.** On a grid where all real blocks are full and nothing is coarser, use whole real blocks for the same-grid exchange. Transfers between grids still use virtual blocks.
 
### 2.1 Grids and block lists
 
**Change** in `BuildGMGBlockLists`:
 
```cpp
gmg_min_level_    = m - max_block_coarsenings;
logical_level     = std::max(gmg_level + base_block_coarsenings, m);
block_coarsenings = base_block_coarsenings
                  + std::max(m - base_block_coarsenings - gmg_level, 0);
```
 
This reduces to the current formulas for `m = 0`. For the same virtual blocks and domain, any `k` gives the same sequence of grid resolutions.
 
- **Coarsening shrinks virtual blocks.** On every grid that exchanges between them, require `(u >> block_coarsenings) >= 2 * nghost`. With `u = 4` and 2 ghosts, `base_block_coarsenings` must be 0.
- **Virtual gids need no change.** The forest already numbers internal nodes, and the offset per block coarsening still works.
- Extend the real-block map to internal nodes. Use the real block at that origin if it already exists for leaves. Otherwise create one that holds only internal nodes.
- **Ranks do change.** `ranklist[GetLeafGid(loc)]` gives the rank of the lower-left leaf below an internal node. That can differ from the rank of the real block holding the node. Use the real block's rank everywhere. For a real block with only internal nodes, every rank must pick the same one: suggested, the rank of the lower-left leaf below its first internal node.
- Replace the test on `IsLowerLeftRepresentativeOf` with a loop over internal nodes whose real block is on this rank.
 
**Test:** list the grids, real blocks and active virtual blocks. Compare with `u`-wide blocks at `k = 1`.
 
### 2.2 Neighbour lists for each grid
 
**Change** in `SetMeshBlockNeighbors`, `SetGMGNeighbors`, `ForEachBoundary` and `TagMap::AddMeshDataToMap`:
- Build same-grid, composite-finer, coarser and finer lists for the virtual blocks active on that grid. Work out the flags of section 4.6 with the siblings active on that grid.
- **One real block can need both kinds of synchronisation.** Today a leaf block on two grids sends itself an empty message, and an internal block receives from finer blocks. A real block can now hold both. `GetNeighborsOnFinerGMGGrid`, `GetNeighborsOnCoarserGMGGrid` and `TagMap` choose one list per block. Make the choice per virtual block, and replace `IsLeafLL()` in the same way.
- 1510 already keeps `HasCoarserNeighbors` per grid and passes the grid to the `ProResInfo` creators. It should be true if any virtual block active on that grid has a coarser neighbour.
 
**Test:** the exchange test of step 1.4 on every multigrid level, and the same for transfers between grids.
 
### 2.3 Solver kernels
 
| Code | Change |
|---|---|
| Dot products, norms, `GlobalMin` and other reductions | mask for the grid in use |
| `AddFieldsAndStoreInteriorSelect` (two versions) | select internal nodes, not blocks. One version tests for an empty neighbour list; the other uses `!IsLeafLL() \|\| block_coarsenings != 0` |
| `SetToZero`, `CopyData`, `AddFieldsAndStore` | they write whole real blocks. Confirm this is safe on every grid where they run |
| `internal_prolongation.hpp` | its `Restrict` writes the whole coarse buffer. Confirm nothing there is still needed |
| Operators that call `GetLevel(b, off...)`, such as `poisson_equation.hpp` and `diffusion_equation.hpp` | loop over faces of virtual blocks that touch a coarser one |
 
### 2.4 Smoothers from PR 1510
 
**In-place smoothers must not update inactive cells.** A half sweep over the whole real block would change the shells inside it, and the next half sweep reads them.
 
| Code | Change |
|---|---|
| `BlockRBGS` | it already skips cells whose inverse diagonal is zero. Set the inverse diagonal to zero in every inactive cell of the grid, also when `block_overlap = 0` |
| `FreezeOverlapGhosts` | it returns early for interior cells, and uses `IsSameLevelNeighbor` for ghosts. With overlap, a shell cell may be updated only if a same-level virtual block holds it |
| `ColourJacobiFromAx` | it has no such mechanism. Skip inactive cells |
| `ExtractCouplings`, `RestoreLowerCouplings` with `symmetric_couplings` | the lower coupling is kept only for the first cells of a block. Keep and restore it for the first cells of every virtual block whose lower neighbour is inactive or a ghost |
| `SharedWithFinerBlock` | uses `GetLevel` with offsets. Needs the version per virtual block |
 
Colours need no change: `(i + j + k) & 1` uses indices of the real block, so all virtual blocks in it agree.
 
### 2.5 Storage shared between grids
 
Today a leaf block and the parent of its refined neighbour are separate blocks. They can now be parts of one real block. Filling a leaf's shell then writes into cells of an internal node on another grid.
 
From reading `mg_solver.hpp`, the V-cycle looks safe if the empty self-messages of step 2.2 keep their order. **This has not been verified.** For each field, list every write to a shell that overlaps an internal node, and check that the internal value is no longer needed or is restricted again first:
 
| Field | What to check |
|---|---|
| `u` | shells filled on grid `L + 1` before the restricted `u` arrives on grid `L`, and not between its arrival and the copy to `u0` |
| `res_err` | read by the prolongation send before the finer grid fills shells |
| right-hand side | the FAS right-hand side of internal nodes is not overwritten. 1510 exchanges it when `block_overlap > 0`, and `develop` exchanges it for non-cell fields |
| operator coefficients and couplings | set once at set-up. A later leaf-grid exchange may rewrite part of them. This is harmless only if ghost restriction and multigrid restriction use the same operator |
 
**The fill of unused cells (section 4.10) has the same problem.** On a multigrid mesh it must skip internal nodes that a composite grid still needs.
 
Add a debug mode that records the values of internal nodes when they are set and compares them when they are next read. If a field fails, reorder the operations or give it separate storage. Ask the owner which.
 
### 2.6 Tests
 
- **Same iteration history with SRJ smoothers.** `u = 16` in 16³, 32³ and 64³ real blocks (`k` = 1, 2, 4) gives the same residual at each iteration, to round-off.
- **`BlockGS` will differ with `k`, correctly.** It sweeps each real block with frozen ghosts, so a larger real block couples more cells per sweep. Check that the converged solution agrees and that convergence is no slower than with `u`-wide blocks.
- The `poisson_gmg` regression for `k` = 1, 2, 4, 8, for each smoother and preconditioner, with FAS on and off, on static and adaptive meshes.
- `k = 1` is bitwise identical to the baseline.
 
**Stage 2 is done when** these pass on 1 and several ranks, on CPU and GPU, and the multigrid guard is removed.
 
---
 
## 7. Tests used throughout
 
### 7.1 Exact counts for a point at the centre of one tree
 
Set-up: one non-periodic tree whose root is one real block. Refine it uniformly to level `m`. Then, `n` times, call `Refine` on every finest leaf that touches the centre.
 
Interfaces are counted from both sides, so covered plus uncovered is the total size of all `FindNeighbors` lists. Each uncovered one needs a buffer. *Kept* is what remains after section 4.6.
 
| dims | `n` | `k` | virtual blocks | real blocks | covered | uncovered | kept |
|---|---|---|---|---|---|---|---|
| 2 | 4 | 1 | 40 | 40 | 0 | 260 | 260 |
| 2 | 4 | 2 | 52 | 16 | 120 | 228 | 200 |
| 2 | 4 | 4 | 64 | 17 | 152 | 284 | 244 |
| 2 | 4 | 8 | 112 | 17 | 488 | 284 | 244 |
| 3 | 4 | 1 | 176 | 176 | 0 | 3272 | 3272 |
| 3 | 4 | 2 | 232 | 32 | 1456 | 2984 | 1976 |
| 3 | 4 | 4 | 288 | 33 | 2032 | 3576 | 2368 |
| 3 | 4 | 8 | 736 | 33 | 11232 | 3576 | 2368 |
| 3 | 10 | 1 | 512 | 512 | 0 | 10280 | 10280 |
| 3 | 10 | 2 | 568 | 80 | 3472 | 7976 | 5624 |
| 3 | 10 | 4 | 624 | 81 | 4048 | 8568 | 6016 |
| 3 | 10 | 8 | 1072 | 81 | 13248 | 8568 | 6016 |
 
By hand, for 3D: each intermediate level has 56 real blocks at `k = 1` and 8 at `k = 2`. For `k >= 4` the root block also survives, which gives the extra 1.
 
**These counts are confirmed.** A separate model and Parthenon's own `Forest` code (PR 1509 plus `1b2a409d1`) give the same numbers. The program, `virtual_block_check.cpp`, comes with this plan and can be turned into a unit test. It also ran 276 random remeshes in 1D, 2D and 3D, periodic and not, with several trees and `k` up to 8. In every one:
 
- neighbours were at most one level apart;
- no channel key was duplicated, and the send and receive keys matched one to one;
- `MeshLayoutOverlap` accepted the old and new virtual layouts.
 
A second program, `redundant_interface_check.cpp`, tested the dropping rule on 276 random meshes of the same kinds and on the shells and points of section 4.6. The kept transfers filled every ghost cell that all of them filled.
 
Both cover trees with the same orientation only. They test bookkeeping and index boxes for cell-centred fields, not Parthenon's buffers, `CalcIndices` or data.
 
### 7.2 Same virtual blocks in different real blocks
 
Fix the domain, `u`, the refinement criteria and the timestep rule. Run with `b = u`, `2u` and `4u`. The refined regions, active cells, timesteps and solution on active cells must agree to round-off. This tests offsets, exchange, flux correction, flags, masks and remeshing together. Use advection of a moving feature with adaptive refinement, for `u` = 8 and 16.
 
### 7.3 Invariants to assert in debug builds
 
- Each virtual block has exactly one slot in a real block.
- Active cells cover the domain exactly once.
- Each send key has exactly one matching receive key.
- No active cell is NaN after an exchange when unused cells are filled with NaN.
 
### 7.4 Multigrid
 
See step 2.6.
 
---
 
## 8. Defaults for open choices
 
Use the default and mention it in the PR. The owner may change any of these.
 
| Choice | Default |
|---|---|
| How to land it | stacked PRs on 1509 |
| Name of the parameter for `k` | `parthenon/mesh/virtual_blocks_per_side` |
| Block-level refinement callbacks with `k > 1` | apply to all virtual blocks of the real block, warn once |
| Unused cells | fill from the nearest active cell |
| `k > 1` without coalesced communication | allowed, with a warning |
| Buffers | one per kept interface; do not merge |
| Different `k` per direction | not supported |
 
## 9. Left for later
 
- **Trimming coarse-to-fine transfers.** A coarser neighbour sends `nghost` extra cells towards a sibling position. They are redundant if that sibling is active. Trimming them brings the cells sent to within about 10% of *unique* in the cases of section 4.6, but it changes index ranges, not only the list.
- **Merging the remaining buffers** from one source to one real block. Profile first.
- **Free placement.** Only the origin rule should change. Real blocks must stay inside one tree. A useful early test is a lattice shifted by a fixed number of virtual blocks.
- **Swarms.** Particle ownership and neighbour buffers are per block.
 
## 10. Noticed while reading, unrelated to this work
 
In `UpdateMeshBlockTree`, `std::sort(&(clderef[0]), &(clderef[ctnd - 1]), ...)` passes the last element as the end iterator, so the last entry is never sorted. Fixing it could change `k = 1` results, so raise it with the owner instead of changing it here.