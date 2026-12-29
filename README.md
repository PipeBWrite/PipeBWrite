# PipeBWrite

This repository serves as the top-level entry point for **PipeBWrite**, linking the kernel implementation and the artifact evaluation (AE) suite via both direct links and Git submodules.

## Repositories

| Component | Repository | Default Branch | Description |
| --- | --- | --- | --- |
| **Linux Kernel** | [https://github.com/PipeBWrite/linux](https://github.com/PipeBWrite/linux) | `AE` | Modified Linux kernel (`6.9.0-dsamod+`) containing the PipeBWrite implementation and `arch/x86/configs/pbw_ae_defconfig`. |
| **Artifact Evaluation** | [https://github.com/PipeBWrite/ae_artifact](https://github.com/PipeBWrite/ae_artifact) | `AE` | Runnable benchmark harness, workload dependencies (RocksDB/YCSB, Kafka, command-line tools, FIO, Log4j, ablation tests), and figure-rendering scripts. |

## Quick Start

### Option 1: Clone with Git Submodules

Cloning this repository recursively checks out `linux/` and `ae_artifact/` as sibling directories, matching the default `../linux` path expected by the artifact scripts:

```bash
git clone --recursive https://github.com/PipeBWrite/PipeBWrite.git
cd PipeBWrite/ae_artifact
```

If you already cloned without `--recursive`, initialize the submodules with:

```bash
git submodule update --init --recursive
```

To pull the latest commits from the tracked `AE` branches:

```bash
git submodule update --remote
```

### Option 2: Clone Repositories Directly

Alternatively, clone the two repositories directly as sibling directories:

```bash
git clone https://github.com/PipeBWrite/linux.git
git clone https://github.com/PipeBWrite/ae_artifact.git
cd ae_artifact
```

## Build & Evaluation Instructions

For full environment setup, kernel build/installation, preflight checks, running benchmarks, and generating paper figures, please refer to the [Artifact Evaluation README](https://github.com/PipeBWrite/ae_artifact#readme) (`ae_artifact/README.md`).
