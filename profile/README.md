# Rift-Intelligence

Tools and languages for systems and ML engineering.

## Projects

### [KernRift](https://kernrift.org)

A self-hosted bare-metal systems programming language. Single-pass SSA IR
backend, graph-coloring register allocation, no LLVM, no assembler.
Cross-platform fat binaries (Linux / macOS / Windows / Android × x86_64 /
arm64) in a single `.krbo`. Designed for kernel and driver development.

→ [Source](https://github.com/Rift-Intelligence/KernRift) · [Website](https://kernrift.org)

### [MLRift](https://mlrift.org)

A sibling language for ML systems work. Shares KernRift's compiler core
and adds GPU/HIP support and ML-oriented runtime. Used to run llama-1b
and Qwen3 inference directly from `.mlr` source.

→ [Source](https://github.com/Rift-Intelligence/MLRift) · [Website](https://mlrift.org)

### [KernRift-bootstrap](https://github.com/Rift-Intelligence/KernRift-bootstrap)

Pre-built bootstrap binaries used to build KernRift from source on a
clean machine.

## Author

Created and maintained by [Pantelis Christou](https://github.com/Pantelis23).
