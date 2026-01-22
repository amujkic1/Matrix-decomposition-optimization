# CUDA LU Decomposition with Tiling

This project implements **LU decomposition** of large dense matrices using **CUDA**.  
Multiple GPU-based implementations are provided, ranging from a simple baseline to
optimized **blocked (tiled)** and **accelerated** versions using shared memory.

The code is written in **CUDA C++** and demonstrated inside a Jupyter Notebook using
`nvcc4jupyter`.

---

## Features

- LU decomposition of large, dense, diagonally dominant matrices
- GPU acceleration using CUDA
- Multiple implementations:
  - Simple (naive) implementation
  - Blocked (tiled) LU decomposition
  - Optimized version with additional checks
- Shared memory usage for performance
- Runtime measurement
- Optional reconstruction and printing of **L** and **U** matrices

---
