# Compiling on LC Machines

libROM provides several CMake toolchains which can be used with the `compile.sh` script to compile libROM on the LLNL LC machines. Specific toolchains can be specified with the `-t` option to `compile.sh`. Toolchains are present in the `cmake/toolchains/` directory.

For TOSS4 machines, refer to the [Quartz section](#quartz) below. For IBM Power9 machines, refer to the [Lassen section](#lassen) below.

**Note**: Due to shared directories across the LC machines, please be sure to either clone libROM uniquely for each machine, or if using a single libROM folder, be sure to remove all folders present in `dependencies/` before compiling on a different machine.

## Quartz

The `compile.sh` script is setup to for Intel-TOSS4 systems by default using the `default-toss_4_x86_64_ib-librom-dev.cmake` toolchain. This will use the LC system default compilers with MVAPICH and Intel MKL. In most cases, this should be sufficient for compiling on Quartz-like machines, e.g, `./scripts/compile.sh -g -m`.

For specific compiler versions, the following toolchains are available:

- Intel 21.6.0 compiler: `ic21-toss_4_x86_64_ib-librom-dev.cmake`
- GNU 12.1.1 compiler: `gnu12-toss_4_x86_64_ib-librom-dev.cmake`


## Lassen

Due to some of the system module defaults and how the libROM dependencies are compiled, the following modules will need to be loaded before using `compile.sh` with the toolchain.

```sh
module load cmake/3.23.1
module load gcc/12.2.1
module load lapack/3.11.0-gcc-11.2.1
export CFLAGS="-mcpu=powerpc64le -mtune=powerpc64le"
export CXXFLAGS="-mcpu=powerpc64le -mtune=powerpc64le"
```

**Note:** if libROM has not been cloned from scratch, be sure to remove all folders in `dependencies/` to ensure they get recompiled for the correct architecture.

The `gnu12-rhel_7_ppc64le_ib_p9-dev.cmake` toolchain can be then used to compile libROM (with MFEM and GSLIB):
```sh
./scripts/compile.sh -d -g -m -t cmake/toolchains/gnu12-rhel_7_ppc64le_ib_p9-dev.cmake
```