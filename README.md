# 🌾 AgriScale · District Crop Yield MapReduce Lab

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-0F766E?style=for-the-badge&logo=github)](https://8848-gaurang-karn-np.github.io/agriscale-mapreduce-lab8848/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_(Vanilla_JS)-D97706?style=for-the-badge)](#)
[![SDG 2 & 13](https://img.shields.io/badge/UN_SDG-2_%26_13-14B8A6?style=for-the-badge)](#)

An interactive, client-side **Hadoop MapReduce simulator and agricultural climate-risk dashboard**. AgriScale executes a 3-stage distributed data pipeline directly in the browser to clean crop production records, benchmark combiner/partitioner optimizations, and identify districts facing high yield volatility.

---

## ✨ Key Features

* **One-Click Instant Demo:** Loads a synthetic multi-state Indian crop production dataset and runs all three MapReduce jobs immediately.
* **Interactive Pipeline Telemetry:** Visualizes record counts across Input → Clean → Map → Combine → Shuffle → Reduce → Rank stages, complete with Hadoop-style job counters.
* **Guided Distributed Systems Scenarios:** One-click presets to demonstrate a **Balanced Cluster**, **Partition Data Skew** (Region partitioner with 8 reducers), and **Network Bottlenecks** (Combiner OFF vs. ON).
* **Climate Risk Matrix (SDG 2 & SDG 13):** Interactive SVG scatter plot with a shaded **High Climate Risk Watchlist** quadrant (low mean yield + high Coefficient of Variation) and custom hover tooltips.
* **Stage Record Inspector:** Inspect raw key-value pairs at every intermediate stage (Split 0 Map output, Combiner output, and merge-sorted Reducer 0 input).
* **Offline-First & Exportable:** Drag-and-drop any compatible CSV, export `clean.tsv`, `agg.tsv`, and `rank.tsv`, or print a clean PDF report. Includes Light/Dark theme support.

---

## 🏗️ 3-Stage MapReduce Architecture

1. **Job 1 — Data Cleaning & Yield Computation**
   * Filters malformed rows, missing values, zero-area records, and excluded crops (e.g., Coconut).
   * Computes yield in tonnes per hectare ($\text{Yield} = \text{Production} / \text{Area}$).
2. **Job 2 — Aggregation with Combiner & Custom Partitioner**
   * **Map:** Emits `(State, District|Crop|Season)` with partial statistics `(sum, sum², n, min, max)`.
   * **Combine (Optional):** Pre-aggregates per split to measure network shuffle byte reduction.
   * **Partition:** Supports Java-style state hashing (`KeyFieldBasedPartitioner`) or geographic regional grouping (`RegionPartitioner`).
   * **Reduce:** Computes population standard deviation ($\text{SD}$) and Coefficient of Variation ($\text{CV} = \text{SD} / \text{Mean}$).
3. **Job 3 — Climate Stability Ranking**
   * Filters district-crop pairs by a configurable minimum-years threshold and ranks the least stable districts (highest CV) per crop and season.

---

## 🚀 Usage

### Online
Open the live dashboard directly in your browser:  
👉 **[https://8848-gaurang-karn-np.github.io/agriscale-mapreduce-lab8848/](https://8848-gaurang-karn-np.github.io/agriscale-mapreduce-lab8848/)**

### Local
No build step or server required:
```bash
git clone [https://github.com/8848-gaurang-karn-np/agriscale-mapreduce-lab8848.git](https://github.com/8848-gaurang-karn-np/agriscale-mapreduce-lab8848.git)
cd agriscale-mapreduce-lab8848
# Open index.html in any modern web browser
