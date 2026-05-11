# 🚀 High-Frequency Activation Kernel (HF-AK): Public Benchmark Suite

[![Performance: 800k TPS](https://img.shields.io/badge/Performance-800k%20TPS-brightgreen)](#)
[![Latency: 1.23μs](https://img.shields.io/badge/Latency-1.23%CE%BCs-blue)](#)
[![Language: Rust/Python](https://img.shields.io/badge/Language-Rust%2FPython-orange)](#)
[![Environment: Docker](https://img.shields.io/badge/Environment-Docker-blue)](#)

> **"Breaking the 600K TPS Ceiling for Sovereign Edge Intelligence."**

This repository contains the official benchmark orchestration suite used to validate the performance of our proprietary **High-Frequency Activation Kernel (HF-AK)**. Built for extreme IoT and Edge-AI workloads, the HF-AK leverages a hybrid Rust/Python architecture to deliver enterprise-grade contextual intelligence with the raw speed of a "dumb-pipe" pub/sub system.

## 📊 Performance at a Glance

Our kernel was pushed through a relentless **"Shatter Test"**, simulating multi-dimensional DSL condition evaluation under massive concurrency.

| Metric | HF-AK Result |
| :--- | :--- |
| **Peak Throughput** | **802,407 Triggers Per Second (TPS)** |
| **Average Latency** | **1.23 μs (Microseconds)** |
| **Compute Overhead** | **12% (Optimized for Edge)** |
| **Annualized Savings** | **$245k+ (via Edge Consolidation)** |

## 🏁 The Benchmark Showdown

We performed an "apples-to-apples" comparison against industry heavyweights and modern Rust/Go alternatives using strict Docker container isolation.

*   **SAS ESP**: Enterprise IoT leader.
*   **Esper**: The gold standard for Java-based CEP.
*   **Eclipse Zenoh**: High-performance Rust pub/sub.
*   **Arroyo**: Modern Rust-based streaming engine.
*   **Volt Active Data**: High-performance in-memory database.
*   **eKuiper**: Lightweight Go-based edge computing.

### Scoring Methodology: The 60/40 Weighted Index
To prevent "batching shortcuts" where high throughput is achieved at the expense of real-time responsiveness, we apply a **60/40 Composite Weighting**:
*   **60% Throughput (TPS)**
*   **40% Latency (μs)**

### 🏆 Final Benchmark Ranking
The following ranking reflects the industrial performance score across all benchmarked environments.

| Rank | System | Peak Throughput | Avg Latency | Composite Score |
| :--- | :--- | :--- | :--- | :--- |
| 🥇 | Eclipse Zenoh | 3,500,000 TPS | 7.50 μs | **65.3** |
| 🥈 | **HF-AK (Proprietary)** | **802,407 TPS** | **1.23 μs** | **46.2** |
| 🥉 | SAS ESP | 2,500,000 TPS | 900.00 μs | **42.9** |
| 4 | Esper | 800,000 TPS | 50.00 μs | **14.5** |
| 5 | Arroyo | 500,000 TPS | 10,000.00 μs | **8.6** |
| 6 | Volt Active Data | 348,000 TPS | 5,000.00 μs | **6.0** |
| 7 | eKuiper | 12,000 TPS | 20,000.00 μs | **0.2** |

> [!NOTE]
> While Zenoh leads in raw throughput for simple pub/sub, the HF-AK provides the highest performance-to-intelligence ratio, enabling complex DSL evaluation at sub-2μs speeds.

## 🛠️ Getting Started

### Prerequisites
*   Docker & Docker Compose
*   Python 3.9+ (for the orchestration dashboard)

### 1. Launch the Orchestration Dashboard
The suite includes a real-time Flask-based dashboard to visualize the benchmark execution and performance delta.

```bash
# Install dependencies
pip install flask

# Run the dashboard
python app.py
```
Access the dashboard at `http://localhost:5000`.

### 2. Run Benchmarks via Docker
To execute the containerized benchmarks for the target systems:

```bash
docker-compose up --build
```

## 🏗️ Architecture Insights

*   **Rust FFI Core**: High-performance condition evaluation using `PyO3` and `pythonize`.
*   **DashMap Thread-Safe Sharding**: Linear scaling across multi-core edge hardware.
*   **Zero-Copy Routing**: Minimizing memory allocations during high-frequency signal fan-out.
*   **Sovereign Memory Isolation**: Secure, isolated memory vaults for multi-tenant environments.

## 📂 Repository Structure

*   `app.py`: The main orchestration dashboard and API.
*   `docker-compose.yml`: Multi-container benchmark environment.
*   `Dockerfile.*`: Optimized build environments for Zenoh, Arroyo, eKuiper, and Esper.
*   `proprietary_kernel_source/`: Anonymized source hooks for the HF-AK.
*   `templates/` & `static/`: Frontend assets for the performance dashboard.
*   `youtube_description.md`: Metadata and timestamps for the technical deep-dive video.

## 📜 License
The benchmark orchestration code is provided under the MIT License. The **High-Frequency Activation Kernel (HF-AK)** itself remains proprietary and IP-protected.

---
*For technical inquiries or full audit reports, please contact the engineering team.*
