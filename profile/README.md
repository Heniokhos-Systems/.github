# Heniokhos-Systems

Sovereign, zero-dependency compilers and runtimes for bare-metal systems and ML workloads.

## Projects

### [KernRift](https://kernrift.org)

A self-hosted, kernel-first bare-metal systems compiler written in KernRift (bit-identical fixed point, no LLVM, no external assembler or linker). Uses a linear three-address-code IR (non-SSA) with graph-coloring register allocation targeting `x86_64`, `arm64`, `riscv32`, and `xtensa` (`esp32`). Emits 13 formats directly—including ELF, Mach-O, PE, Android, UEFI, Linux `.ko` kernel modules (`--emit=lkm`), `ARX`/`ARXMOD`, `fatimage`, and 8-target KrboFat fat binaries.

→ [Source](https://github.com/Heniokhos-Systems/KernRift) · [Website](https://kernrift.org)

### [MLRift](https://mlrift.org)

A self-hosted, ML-first AOT compiler forked from KernRift. Ships native AMDGCN (`gfx1100`/`gfx1030`) emission over raw `/dev/kfd` with zero ROCm DSOs, an NVIDIA PTX backend verified on Blackwell (`sm_120`) over a zero-toolkit CUDA Driver API runtime, dynamic ELF linking, native GGUF/Safetensors/BPE inference, and bit-exact IEEE-754 SNN primitives (`std/snn.mlr`).

→ [Source](https://github.com/Heniokhos-Systems/MLRift) · [Website](https://mlrift.org)

### [KernRift-bootstrap](https://github.com/Heniokhos-Systems/KernRift-bootstrap)

Frozen Rust seed compiler and bootstrap binaries used to build KernRift from source on a clean machine.

## Author

Created and maintained by [Pantelis Christou](https://github.com/Pantelis23) · `contact@heniokhos.com`
