# Matrix & Tensor Performance Lab

A reproducible systems-performance laboratory for exploring matrix algorithms, tensor computations, and the relationship between algorithmic complexity and real hardware performance.

The project begins with matrix multiplication and will grow incrementally into broader experiments inspired by modern research in matrix multiplication and tensor networks.

## Project goals

- Implement equivalent computational workloads using different execution strategies.
- Compare correctness, runtime, throughput, scaling behavior, and resource costs.
- Separate algorithmic improvements from hardware- and implementation-level effects.
- Produce repeatable benchmarks with documented hardware, compiler, and software configurations.
- Connect theoretical ideas from computational complexity and tensor networks to practical experiments without assuming that asymptotic improvements automatically translate into faster execution.

## Initial scope: matrix multiplication

The first milestone is a set of comparable matrix-multiplication implementations:

1. **Scalar CPU** — a straightforward baseline implementation.
2. **Vectorized CPU (SIMD)** — an implementation that uses CPU vector instructions where supported.
3. **CUDA GPU** — GPU implementations targeting NVIDIA CUDA-capable hardware.

All implementations must compute the same mathematical operation and be validated against a trusted reference before performance comparisons are considered meaningful.

### Benchmark dimensions

The initial benchmark suite is intended to report:

- Matrix dimensions and data types.
- Correctness and numerical error.
- Execution time, using repeated measurements.
- Summary statistics (at minimum median and spread).
- Throughput (GFLOP/s), with the operation-count convention documented.
- Scaling across problem sizes.
- CPU, GPU, compiler, CUDA, and build configuration.
- CUDA kernel execution time separately from host-to-device and device-to-host transfer time; end-to-end time should also be reported.

Benchmark methodology and measurement limitations will be documented alongside the implementations.

## Planned growth

The project is designed to expand in stages:

- Matrix multiplication: scalar CPU, SIMD CPU, and CUDA GPU.
- Classical algorithm comparisons and selected algorithmic variants.
- Tensor-network simulation experiments.
- Sorting, routing, and data-movement experiments.
- Compression and other exploratory algorithmic-performance experiments.

These are planned directions, not claims of completed functionality. Each stage will be introduced with a defined scope, correctness criteria, and reproducible measurements.

## Repository organization

The directory structure will evolve as implementation work is added. The intended separation is:

- `src/` — implementation code.
- `include/` — shared C/C++ interfaces, where appropriate.
- `benchmarks/` — benchmark drivers and experiment definitions.
- `tests/` — correctness and regression tests.
- `docs/` — design notes, methodology, and experiment reports.
- `scripts/` — repeatable build and benchmark helpers.

The actual layout will be documented as it is established; this overview does not imply that these directories already exist.

## Development workflow

- `main` is reserved for reviewed, versioned releases.
- `develop` is the integration branch.
- Work is developed on focused feature branches, for example `feature/scalar-matmul`, `feature/simd-matmul`, and `feature/cuda-matmul`.
- Feature branches are proposed to `develop) through pull requests.
- Changes from `develop` to `main` are made through a separately reviewed release pull request.
- Releases will use Semantic Versioning (for example, `v0.1.0`).

Do not commit feature work directly to `main` or `develop`.

## Reproducibility principles

Every published performance result should include enough information to understand how it was produced:

- Exact source revision or release.
- Hardware model and relevant device capabilities.
- Operating system and driver/runtime versions.
- Compiler and build options.
- Input dimensions, data types, and algorithm variant.
- Warm-up policy, repetition count, and timing boundaries.
- Whether data transfer, allocation, synchronization, and setup costs are included.

Performance claims should be based on repeated measurements and should distinguish kernel-only results from end-to-end results.

## Current status

This repository is at its initial setup stage. The first implementation milestone is to establish the project structure, build system, correctness tests, and scalar matrix-multiplication baseline before adding SIMD and CUDA variants.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## AI-assisted development

AI tools may be used to support research, implementation, documentation, and code review. Technical decisions, benchmark methodology, test results, and merged changes remain subject to human review. Contributors should be able to explain and reproduce the work they submit.
