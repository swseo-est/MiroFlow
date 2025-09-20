# Data Directory

This directory serves as the central location for storing datasets used for evaluating and benchmarking the AI agents.

## Purpose

The primary purpose of this directory is to hold the data required to run the various benchmarks supported by the MiroFlow framework, such as GAIA, HLE, BrowserComp, and others. The evaluation scripts (`scripts/run_evaluate_*.sh`) and benchmark configurations (`config/benchmark/*.yaml`) are configured to look for data within this directory.

## Contents

This directory is initially populated with example files like `FSI-2023-DOWNLOAD.xlsx`. However, to run the full suite of benchmarks, you must download the official datasets.

## Setup and Data Population

The project provides a script to automate the download and preparation of the necessary datasets from sources like Hugging Face. To populate this directory, you typically need to:

1.  **Request Access:** Gain access to the private datasets on Hugging Face (e.g., GAIA, HLE).
2.  **Configure Environment:** Set up your Hugging Face API token in the `.env` file.
3.  **Run Download Script:** Execute the `scripts/run_prepare_benchmark.sh` script, which will download and structure the datasets into the appropriate subdirectories within this `data/` folder.

After running the script, this directory will contain subdirectories for each benchmark (e.g., `gaia-val`, `hle`, `browsecomp-test`, etc.).
