
The following is an incomplete description of what may (or may not!) matter for performance in Parthenon-based codes.

Your mileage may vary signifcantly because performance is impacted by many factors including (but not limited to):
- device type (i.e., generation of GPU or CPU given different memory architecture and bandwidths)
- problem size
- block size
- numer of blocks per rank
- number of ranks per device
- number of independent variables
- load imbalance


## Three advices for optimal performance
1. Benchmark
2. Profile
3. Test
-> In summary, don't trust your guts and measure what matters.

## How to measure performance
- total time to solution
- number of cell-updates per second

## Practical examples

- Focus on environment/runtime parameters., i.e., performance differences in"identical" simulations
- Individual kernel performance is a separate beast.
- As is finding the "best" block size and refinement criteria for an AMR simulation.

To get a high level overview of key performance characteristics, we'll use a simple linear wave test with a second order MHD (using VL2 integrator, HLLD Riemann solver, and PLM econstruction).

### Increasing mesh size covered by single block

```bash
$ for MX in 32 64 128 256; do MB=$MX; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee single.out.$MX.$MB; done
```

Note that the 256^3 mesh crashed with an `what():  Kokkos::Impl::ParallelFor<Cuda, TeamPolicy> could not find a valid execution configuration.`  (or previously with older Kokkos versions `  what():  Kokkos::Impl::ParallelFor< Cuda > insufficient shared memory` ) error.

While the 256^3 mesh still fits on a single GH200 GPU on JUPITER, using a single 256^3 block does not work because by default AthenaPK explicitly caches data in the flux calculation along the x1 direction in the fast "shared memory" (cache).
The GH200 fits approx. little over 128 cells for an MHD problem.

Two options exists to remedy this:
- (not recommended): disable explicit caching and allocate the the data in device/HBM memory
- reduce the nx1 dimension of the block

Let's try both

```bash
# cache in HBM
$ MX=256 MB=256; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB hydro/scratch_level=1 |& tee single.out.$MX.$MB.hbm

# cache in shared memory
$ MX=256 MB=256; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=128 parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee single.out.$MX.$MB.cache
```

And look at all numbers

```bash
$ grep one-cycles/wallsecond single*
```

<details>    
<summary>Click</summary>
    
```
single.out.32.32:zone-cycles/wallsecond = 2.06e+07
single.out.64.64:zone-cycles/wallsecond = 5.96e+07
single.out.128.128:zone-cycles/wallsecond = 1.29e+08
single.out.256.256.cache:zone-cycles/wallsecond = 2.16e+08
single.out.256.256.hbm:zone-cycles/wallsecond = 2.37e+08
```

- Performance increased by ~10x when using a larger and larger problem size

</details>

### Changing the meshblock size

Now we stick to the 256^3 mesh and vary the block size:

```
$ for MB in 32 64 128; do MX=256; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee fixed256.out.$MX.$MB; done
```

And look at all numbers

```bash
$ grep one-cycles/wallsecond fixed256* single.out.256*
```
<details><summary>Click</summary>
    
```
fixed256.out.256.32:zone-cycles/wallsecond = 1.25e+08
fixed256.out.256.64:zone-cycles/wallsecond = 2.66e+08
fixed256.out.256.128:zone-cycles/wallsecond = 3.33e+08
single.out.256.256.cache:zone-cycles/wallsecond = 2.16e+08
single.out.256.256.hbm:zone-cycles/wallsecond = 2.37e+08
```

- Performance peaks for 8 blocks of 128^3
- This is tied to the parallelization of the ghost zone packing and communication.
  - 0th order answers: this is related to the amount of exposed parallelization. Feel free to ask for more details.

</details>

### Exposing more parallelsism Part 1: `minimum_number_of_teams_for_boundary_kernel`

We again stick to the 256^3 mesh with the single 256^3 block but vary the `parthenon/mesh/minimum_number_of_teams_for_boundary_kernel` parameter, which controls how many teams (group of threads) should be minimally submitted to a GPU when handling ghost zones.


```bash
# cache in HBM
$ MX=256 MB=256; for NTEAM in 1 8 32 64 128 256; do srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB hydro/scratch_level=1 parthenon/mesh/minimum_number_of_teams_for_boundary_kernel=$NTEAM |& tee nteam.$NTEAM.single.out.$MX.$MB.hbm; done

```

And look at all numbers

```bash
$ grep one-cycles/wallsecond nteam.* fixed256.out.256.128 single.out.256* |sort -t . -k 2 -g
```
<details><summary>Click</summary>
    
```

nteam.1.single.out.256.256.hbm:zone-cycles/wallsecond = 2.37e+08
nteam.8.single.out.256.256.hbm:zone-cycles/wallsecond = 2.37e+08
nteam.32.single.out.256.256.hbm:zone-cycles/wallsecond = 2.99e+08
nteam.64.single.out.256.256.hbm:zone-cycles/wallsecond = 3.29e+08
nteam.128.single.out.256.256.hbm:zone-cycles/wallsecond = 3.57e+08
nteam.256.single.out.256.256.hbm:zone-cycles/wallsecond = 3.81e+08
fixed256.out.256.128:zone-cycles/wallsecond = 3.33e+08
single.out.256.256.cache:zone-cycles/wallsecond = 2.16e+08
single.out.256.256.hbm:zone-cycles/wallsecond = 2.37e+08
```

- Performance peaks for a single block with many teams

</details>

### Detour: simple profiling

Kokkos supports loading runtime profiling hooks https://github.com/kokkos/kokkos-tools/

To load `export KOKKOS_TOOLS_LIBS=/e/project1/jureap19/kokkos-tools/profiling/space-time-stack/kp_space_time_stack.so`

```bash
# cache in HBM
$ export KOKKOS_TOOLS_LIBS=/e/project1/jureap19/kokkos-tools/profiling/space-time-stack/kp_space_time_stack.so
$ MX=256 MB=256; for NTEAM in 1 256; do srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB hydro/scratch_level=1 parthenon/mesh/minimum_number_of_teams_for_boundary_kernel=$NTEAM |& tee profile.nteam.$NTEAM.single.out.$MX.$MB.hbm; done
$ unset KOKKOS_TOOLS_LIBS

```

And look at all numbers

```bash
$ grep boundary_communication.cpp::339::SetBounds prof*
```

<details><summary>Click</summary>
```
profile.nteam.1.single.out.256.256.hbm:|   |   |   |-> 5.12e-01 sec 15.5% 100.0% 0.0% ------ 60 boundary_communication.cpp::339::SetBounds [for]
profile.nteam.1.single.out.256.256.hbm:|   |   |-> 1.67e-02 sec 0.5% 100.0% 0.0% ------ 2 boundary_communication.cpp::339::SetBounds [for]
profile.nteam.1.single.out.256.256.hbm:|-> 5.29e-01 sec 16.0% 100.0% 0.0% ------ 62 boundary_communication.cpp::339::SetBounds [for]
profile.nteam.256.single.out.256.256.hbm:|   |   |   |-> 5.41e-02 sec 2.2% 100.0% 0.0% ------ 60 boundary_communication.cpp::339::SetBounds [for]
profile.nteam.256.single.out.256.256.hbm:|-> 5.59e-02 sec 2.3% 100.0% 0.0% ------ 62 boundary_communication.cpp::339::SetBounds [for]
```
</details>

### Detour 2: Simple debugging


```bash
$ export KOKKOS_TOOLS_LIBS=/e/project1/jureap19/kokkos-tools/debugging/kernel-logger/kp_kernel_logger.so
$ MX=256 MB=256; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB hydro/scratch_level=0
$ unset KOKKOS_TOOLS_LIBS

```

giving
```
KokkosP: Executing fence on device 0 with unique execution identifier 359
KokkosP: driver.cpp::148::Execute
KokkosP:   multistage.hpp::40::Step
KokkosP:         Kokkos::deep_copy: copy between contiguous views, pre view equality check
KokkosP: Execution of fence 359 is completed.
KokkosP: Executing fence on device 33554432 with unique execution identifier 360
KokkosP: driver.cpp::148::Execute
KokkosP:   multistage.hpp::40::Step
terminate called after throwing an instance of 'std::runtime_error'
  what():  Kokkos::Impl::ParallelFor<Cuda, TeamPolicy> could not find a valid execution configuration.
[jpbo-011-31:120958] *** Process received signal ***
[jpbo-011-31:120958] Signal: Aborted (6)
[jpbo-011-31:120958] Signal code:  (-6)
[jpbo-011-31:120958] [ 0] linux-vdso.so.1(__kernel_rt_sigreturn+0x0)[0x40003a2407e8]
[jpbo-011-31:120958] [ 1] /lib64/libc.so.6(+0x82d88)[0x4000409b2d88]
[jpbo-011-31:120958] [ 2] /lib64/libc.so.6(raise+0x1c)[0x40004096abfc]
[jpbo-011-31:120958] [ 3] /lib64/libc.so.6(abort+0xe8)[0x400040957274]
[jpbo-011-31:120958] [ 4] /e/software/default/stages/2026/software/GCCcore/14.3.0/lib64/libstdc++.so.6(_ZN9__gnu_cxx27__verbose_terminate_handlerEv+0x178)[0x400040683878]
[jpbo-011-31:120958] [ 5] /e/software/default/stages/2026/software/GCCcore/14.3.0/lib64/libstdc++.so.6(+0xb102c)[0x40004068102c]
[jpbo-011-31:120958] [ 6] /e/software/default/stages/2026/software/GCCcore/14.3.0/lib64/libstdc++.so.6(_ZSt10unexpectedv+0x0)[0x400040678a7c]
[jpbo-011-31:120958] [ 7] /e/software/default/stages/2026/software/GCCcore/14.3.0/lib64/libstdc++.so.6(+0xb13c4)[0x4000406813c4]

```

### Logical packing of blocks: `packs_per_rank`

Let's stick to the 256^3 mesh and block size of 64 (so we have a total of 64 blocks).
Parthenon transparently handles multiple blocks at the same time (in a single kernel launch)
and the number of blocks in pack are controlled by the `parthenon/mesh/pack_size` parameter
(which defaults to `-1`, i.e., a single pack for all blocks as it performs best on average on devices.

```bash
$ for NP in 1 2 4 8 16 32 64; do MX=256 MB=64; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB parthenon/mesh/packs_per_rank=$NP |& tee pack.out.$MX.$MB.$NP; done
```

And look at all numbers

```bash
$ grep one-cycles/wallsecond pack.out* | sort -t . -k 5 -n
```
<details>    
<summary>Click</summary>
    
```
pack.out.256.64.1:zone-cycles/wallsecond = 2.66e+08
pack.out.256.64.2:zone-cycles/wallsecond = 2.56e+08
pack.out.256.64.4:zone-cycles/wallsecond = 2.41e+08
pack.out.256.64.8:zone-cycles/wallsecond = 1.96e+08
pack.out.256.64.16:zone-cycles/wallsecond = 1.68e+08
pack.out.256.64.32:zone-cycles/wallsecond = 1.04e+08
pack.out.256.64.64:zone-cycles/wallsecond = 5.93e+07
```

- More blocks per pack are faster BUT...
- ... this is not always the case -- especially for small block sizes as it also affect communication patters, see https://doi.org/10.1002/cpe.8069 (or https://www.osti.gov/servlets/purl/1993688 for the OA version)
- Always benchmark your specific problem setup and the target machine

![[block_comp_cut.png]]

</details>

#### Comparing raw pack performance

```bash
# cache in HBM
$ export KOKKOS_TOOLS_LIBS=/e/project1/jureap19/kokkos-tools/profiling/space-time-stack/kp_space_time_stack.so
$ for NP in 1 64; do MX=256 MB=64; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB parthenon/mesh/packs_per_rank=$NP hydro/scratch_level=1 |& tee packprof.pack.out.hbm.$MX.$MB.$NP; done
$ MX=256 MB=256 NP=1; srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB parthenon/mesh/packs_per_rank=$NP hydro/scratch_level=1 |& tee packprof.pack.out.hbm.$MX.$MB.$NP
$ unset KOKKOS_TOOLS_LIBS

```
And look at all numbers

```bash
grep one-cycles/wallsecond packprof.pack.out*
grep -m 1 "x1 flux " packprof.pack.out*
grep -m 1 "x2 flux " packprof.pack.out*
```
<details>    
<summary>Click</summary>
    
```
packprof.pack.out.hbm.256.256.1:zone-cycles/wallsecond = 2.35e+08
packprof.pack.out.hbm.256.64.1:zone-cycles/wallsecond = 2.35e+08
packprof.pack.out.hbm.256.64.64:zone-cycles/wallsecond = 5.28e+07

packprof.pack.out.hbm.256.256.1:|   |   |-> 3.33e-01 sec 10.1% 100.0% 0.0% ------ 60 x1 flux [for]
packprof.pack.out.hbm.256.64.1:|   |   |-> 6.49e-01 sec 18.9% 100.0% 0.0% ------ 60 x1 flux [for]
packprof.pack.out.hbm.256.64.64:|   |   |-> 7.32e-01 sec 6.6% 100.0% 0.0% ------ 3840 x1 flux [for]

packprof.pack.out.hbm.256.256.1:|   |   |-> 3.08e-01 sec 9.3% 100.0% 0.0% ------ 60 x2 flux [for]
packprof.pack.out.hbm.256.64.1:|   |   |-> 3.65e-01 sec 10.6% 100.0% 0.0% ------ 60 x2 flux [for]
packprof.pack.out.hbm.256.64.64:|   |   |-> 1.95e+00 sec 17.6% 100.0% 0.0% ------ 3840 x2 flux [for]

```

- Unexpected behavior between x1 and x2 fluxes
- Packing reduces overhead signicantly (most of the time)
</details>

### Running in parallel

Nothing (*) needs to be changed, just increase the number of ranks to be used.

(*) this is highly machine dependent as it's sometimes (let's say often) not trivial to get the correct CPU cores assigned to the correct GPU etc. Always read the system documentation!

#### Not so simple weak scaling

We keep the best performing case (256^3 mesh with 128^3 blocks) as basis and run with 1/2/4 ranks (GPUs).

Reminder: for a weak scaling test we keep the problem size per compute resource constant.


```bash
MB=128;
srun -n 1 --gres=gpu:1 ./athenaPK -i linwave.in parthenon/mesh/nx1=256 parthenon/mesh/nx2=256 parthenon/mesh/nx3=256 parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee weak.out.1
srun -n 2 --gres=gpu:1 ./athenaPK -i linwave.in parthenon/mesh/nx1=512 parthenon/mesh/nx2=256 parthenon/mesh/nx3=256 parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee weak.out.2
```

And look at all numbers

```bash
$ grep one-cycles/wallsecond weak.out*
```
<details>    
<summary>Click</summary>
    
```
weak.out.1:zone-cycles/wallsecond = 3.34e+08
weak.out.2:zone-cycles/wallsecond = 6.52e+08
weak.out.4:zone-cycles/wallsecond = 1.29e+09

```

</details>


#### Simple weak scaling

We keep the best performing case (256^3 mesh with 128^3 blocks) as basis and run with 1/2/4 ranks (GPUs).

Reminder: for a weak scaling test we keep the problem size per compute resource constant.


```bash
MB=128;
srun -n 1 ./athenaPK -i linwave.in parthenon/mesh/nx1=256 parthenon/mesh/nx2=256 parthenon/mesh/nx3=256 parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee weak.out.1
srun -n 2 ./athenaPK -i linwave.in parthenon/mesh/nx1=512 parthenon/mesh/nx2=256 parthenon/mesh/nx3=256 parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee weak.out.2
srun -n 4 ./athenaPK -i linwave.in parthenon/mesh/nx1=512 parthenon/mesh/nx2=512 parthenon/mesh/nx3=256 parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee weak.out.4
```

And look at all numbers

```bash
$ grep one-cycles/wallsecond weak.out*
```
<details>    
<summary>Click</summary>
    
```
weak.out.1:zone-cycles/wallsecond = 3.34e+08
weak.out.2:zone-cycles/wallsecond = 6.52e+08
weak.out.4:zone-cycles/wallsecond = 1.29e+09

```

</details>


#### Simple strong scaling

Again, we keep the best performing case (256^3 mesh with 128^3 blocks) and run with 1/2/4 ranks (GPUs).

Reminder: for a strong scaling test we keep the problem size constant in increase the computing resources to solve it.

```bash
$ for NR in 1 2 4; do MX=256 MB=128 srun -n $NR ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=$MB |& tee strong.out.$NR; done

# one more test case with the problem decomposed into more blocks
$ MX=256 MB=128 NR=4 srun -n $NR ./athenaPK -i linwave.in parthenon/mesh/nx1=$MX parthenon/mesh/nx2=$MX parthenon/mesh/nx3=$MX parthenon/meshblock/nx1=$MB parthenon/meshblock/nx2=$MB parthenon/meshblock/nx3=64 |& tee strong.out.$NR.moreblocks
```

And look at all numbers

```bash
$ grep one-cycles/wallsecond strong.out*
```
<details>    
<summary>Click</summary>
    
```
strong.out.1:zone-cycles/wallsecond = 2.07e+08
strong.out.2:zone-cycles/wallsecond = 3.55e+08
strong.out.4:zone-cycles/wallsecond = 5.72e+08
strong.out.4.moreblocks:zone-cycles/wallsecond = 6.44e+08
```

- As above: always benchmark your specific problem setup and the target machine
</details>