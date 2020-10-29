# Examples

## Profiling on a Cuda device

1. Compile Parthenon with debug symbols (currently the default when not specifically specifying a build type in `cmake`)

2. Build the connector (which allows named regions and kernel names to be properly shown in the profiler rather than the long names deduced from the templates)

```bash
git clone https://github.com/kokkos/kokkos-tools.git
cd kokkos-tools/profiling/nvprof-connector
export CUDA_ROOT=/path/to/cuda
make
```
Now there should be a `kp_nvprof_connector.so` file.

3. Collect the data (using [Nsight Systems](https://developer.nvidia.com/nsight-systems) as `nvprof` and `nvvp` are deprecated)
```bash
# "enable" the Kokkos profiling tool
export KOKKOS_PROFILE_LIBRARY=/path/to/kokkos-tools/profiling/nvprof-connector/kp_nvprof_connector.so
# (for now) make sure to just use a single thread (for a build with OpenMP host space)
export OMP_NUM_THREADS=1

# collect the actual data
nsys profile --delay=60 --duration=10 -o my_profile /path/to/example/advection/advection-example -i ${PARTHENON_ROOT}/tst/regression/test_suites/advection_performance/parthinput.advection_performance parthenon/mesh/nx1=256 parthenon/mesh/nx2=256  parthenon/mesh/nx3=256 parthenon/meshblock/nx1=32 parthenon/meshblock/nx2=32 parthenon/meshblock/nx3=32  parthenon/time/nlim=1000 
```

A sample output may look like
```bash
-----------------------------------------------------------
KokkosP: NVTX Analyzer Connector (sequence is 0, version: 20171029)
-----------------------------------------------------------

Setup complete, executing driver...

cycle=0 time=0.0000000000000000e+00 dt=1.1718750000000000e-03 zone-cycles/wsec = 0.00e+00
cycle=1 time=1.1718750000000000e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 1.22e+06
cycle=2 time=2.3437499999999999e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 4.91e+18
cycle=3 time=3.5156249999999997e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 4.47e+06
cycle=4 time=4.6874999999999998e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 4.47e+06
cycle=5 time=5.8593750000000000e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 4.47e+06
cycle=6 time=7.0312500000000002e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 4.47e+06
cycle=7 time=8.2031250000000003e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 4.47e+06
Collecting data...
cycle=8 time=9.3749999999999997e-03 dt=1.1718750000000000e-03 zone-cycles/wsec = 4.01e+06
cycle=9 time=1.0546874999999999e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 3.78e+06
cycle=10 time=1.1718749999999998e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 3.81e+06
cycle=11 time=1.2890624999999998e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 3.79e+06
cycle=12 time=1.4062499999999997e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 3.80e+06
Processing events...
cycle=13 time=1.5234374999999996e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 2.94e+06
cycle=14 time=1.6406249999999997e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 3.21e+06
Capturing symbol files...
cycle=15 time=1.7578124999999997e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 3.10e+06
cycle=16 time=1.8749999999999996e-02 dt=1.1718750000000000e-03 zone-cycles/wsec = 3.35e+06
Saving temporary "/tmp/nsys-report-7f08-9ec3-9820-3ff4.qdstrm" file to disk...

Sent signal 15 (Terminated) to target application's process group ID = 22342.
Use the kill option to modify this behavior.
Creating final output files...

Processing [==============================================================100%]
Saved report file to "/tmp/nsys-report-7f08-9ec3-9820-3ff4.qdrep"
Report file moved to "/path/to/my_profile.qdrep"
-----------------------------------------------------------
KokkosP: Finalization of NVTX Connector. Complete.
-----------------------------------------------------------
```
Now there should be a `my_profile.qdrep` file (that should be copied to system with a desktop environment).

4. Analyze the data

- Start the GUI (`nsys-ui`)
- Go to Tools - Options  and set "Rename CUDA Kernels by NVTX" to "Yes" to get the Kokkos labels shown on the GUI.
- Open the `my_profile.qdrep` file. The output should look similar to ![](https://user-images.githubusercontent.com/22685568/93839714-d8ef3400-fc5b-11ea-9efa-6896c79d92cd.png)

*Note* that it seems that there's currently a bug that prevents the backtraces for hostcode to be shown properly.
This has been reported and is currently investigated by the Nsights team. Ask @pgrete for more details.

## Profiling with tau 

This example is on RZAnsel.

N.b.: this is a work in progress

### Prerequisites

It appears that you have to build your own version of tau with spack, so that tau and parthenon are built with the same compilers (compiler families?). This example uses gcc-7.3.1 and spectrum-mpi-2020-08-19:
*  Add gcc-7.3.1 to your `~/.spack/linux/compilers.yaml`:
   ```
   - compiler:
     spec: gcc@7.3.1
     paths:
       cc: /usr/tce/packages/gcc/gcc-7.3.1/bin/gcc
       cxx: /usr/tce/packages/gcc/gcc-7.3.1/bin/g++
       f77: /usr/tce/packages/gcc/gcc-7.3.1/bin/gfortran
       fc: /usr/tce/packages/gcc/gcc-7.3.1/bin/gfortran
     flags: {}
     operating_system: rhel7
     target: ppc64le
     modules: [gcc/7.3.1]
     environment: {}
     extra_rpaths: []
   ```

*  Set your `~/.spack/packages.yaml` to know about spectrum-mpi, and to prefer gcc over clang:
   ```
   packages:
     all:
        compiler: [gcc, clang]
   # to prefer gcc to clang and only use spectrum mpi.
        providers:
            mpi: [spectrum-mpi]
     spectrum-mpi:
       version: [2020.08.19]
       modules:
        spectrum-mpi@2020.08.19: spectrum-mpi/2020.08.19
       buildable: False
   ```

*  Verify concretized spec: `spack spec tau+mpi`

*  and install: `spack install tau+mpi`


### Dynamic instrumentation

1.  Build Parthenon. I don't know if you have to do anything special.

2.  Load tau: `spack load -r tau+mpi`

3.  Use `tau_exec` to collect profile data, e.g. like this:
    ```
    jsrun -p 2 -g 1 -c 2 -M "-gpu" tau_exec ../../bld/example/advection/advection-example -i ../../example/advection/parthinput.advection parthenon/time/nlim=10 parthenon/mesh/nx1=256 parthenon/mesh/nx2=128 parthenon/mesh/nx3=64 parthenon/meshblock/nx1=32 parthenon/meshblock/nx2=32 parthenon/meshblock/nx3=32 --kokkos-num-devices=1
    ```

4.  This will create a bunch of `profile.<n>.<m>.<o>` files. These can be read with `pprof` (prints out a text file) or `paraprof` (visual profiler):
    *  `pprof > my_profile.txt`
    *  `paraprof`, then use the File->load option to open the files (if run in the same dir as the `profile.*` files, it loaded them automatically for me)
