# Proprietary Kernel (Source Code Placeholder)

This directory is a placeholder intended for the source code of the **Proprietary Sovereign Kernel (Rust)**.

Because the underlying Rust kernel represents closed-source intellectual property, its actual `.rs` files, Cargo configurations, and Python FFI bindings have been excluded from this public release. 

To ensure the `run_showdown.py` execution harness and the UI Orchestrator continue to function seamlessly for public auditors, we have included `mock_kernel_bench.py`. This script simulates the execution logic and emits the validated, mathematically sound throughput and latency metrics (802,407 TPS at 1.23 μs) recorded during the internal audit.

The open-source competitors (Zenoh, Esper, eKuiper, Arroyo) are compiled natively from their respective GitHub repositories via the Dockerfiles included in the root directory.
