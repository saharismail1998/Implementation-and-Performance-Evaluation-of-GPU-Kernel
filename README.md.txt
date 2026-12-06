
# Assignment 4: CUDA Programming

Course: Selected Topics in Parallel and Distributed Computing

## Requirements

- NVIDIA GPU
- NVIDIA CUDA Toolkit
- NVIDIA CUDA Compiler (nvcc)
- Nsight Compute (ncu) for profiling

## Project Structure

Assignment4_CUDA/
├── src/
│   ├── vec_add.cu
│   ├── matmul.cu
│   └── reduce.cu
├── bin/
├── results/
├── profiling/
├── Makefile
└── README.md

## Compilation

Compile all programs:

```bash
make
```

Compile an individual program:

```bash
make vec_add
make matmul
make reduce
```

## Execution

Run vector addition:

```bash
./bin/vec_add
```

Run matrix multiplication:

```bash
./bin/matmul
```

Run parallel reduction:

```bash
./bin/reduce
```

## GPU Verification

Check GPU availability:

```bash
nvidia-smi
```

Check CUDA compiler:

```bash
nvcc --version
```

## Profiling

Check Nsight Compute:

```bash
ncu --version
```

Profile matrix multiplication:

```bash
ncu ./bin/matmul
```

## Important Note

Performance measurements depend on the GPU model,
CUDA version, driver, and execution environment.

Any illustrative values in the report must be
identified as simulated results, not actual measurements.
