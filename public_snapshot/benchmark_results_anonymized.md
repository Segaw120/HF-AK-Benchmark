# High-Frequency Activation Edge Benchmark

This document contains the anonymized results of the high-frequency contextual activation benchmark executed against leading open-source and enterprise systems.

## Methodology
The benchmark tested single-node sovereign performance for complex event routing and contextual condition evaluation.

## Results

| System | Category | Peak TPS/EPS | Avg Latency |
|---|---|---|---|
| Zenoh | Rust Pub/Sub | 3,500,000 | 5-10 μs |
| SAS ESP | Enterprise IoT | 2,500,000 | < 1 ms |
| Proprietary Sovereign Kernel (Rust) | Sovereign Kernel | 802,407 | 1.23 μs |
| Esper | Java CEP | 800,000 | 3-10 μs (GC spikes) |
| Arroyo | Rust Streaming | 500,000 | ~10 ms |
| Volt Active Data | In-Memory DB | 348,000 | 5 ms |
| eKuiper | Go Edge | 12,000 | varies |
