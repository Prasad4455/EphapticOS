# Study Notes: This Tool Finds the Perfect AI Model for Your Hardware (llmfit)

## Main Concepts

* **The Problem ("Analysis Paralysis")**: With over **3 million publicly available models** on HuggingFace—often split into multiple parameter sizes and quantizations—it is hard to know what will run on your machine without hitting an out-of-memory error.
* **What LLM Fit Does**: It is a **simple terminal tool (Rust TUI)** that scans your local hardware and scores hundreds of models from its database to show which ones will run well and how fast they will perform.
* **Hardware Detection**: It detects your **CPU cores, RAM, GPUs (including multi-GPU setups)**, and any installed **acceleration backends**.
* **Four Scoring Criteria**: Every model is graded on **quality, speed, fit, and context**, which are combined into a single **composite score**.
* **Task-Based Weighting**: The scoring weights shift depending on your goal—**chat** prioritizes speed, while **reasoning** weighs quality higher.
* **How Speed Is Estimated**: Because generating each token requires reading the model's entire weights off VRAM once, LLM Fit matches your GPU's **real memory bandwidth** against the model size to estimate **tokens per second**.
* **Fallbacks & Real Benchmarks**: If a GPU is missing from the bandwidth table, it falls back to per-backend constants (like **CUDA, Metal, or ROCm**). You can also check a **community leaderboard** to see real performance numbers from users with the same hardware.

## Key Definitions

* **LLM Fit**: A terminal-based tool that inspects your computer's hardware and recommends compatible AI models along with expected performance.
* **Composite Score**: A combined rating made from four criteria—**quality, speed, fit, and context**—whose weights change based on your use case.
* **Tokens per Second**: A speed estimate calculated from how fast your VRAM can feed data to your GPU (**memory bandwidth**) relative to the model's size.
* **Quantization**: Compressing a model's precision (for example, down to **8-bit** or **2-bit**) so it fits on limited hardware; LLM Fit estimates the best quantization level for your setup.
* **Acceleration Backends**: Compute frameworks (such as **CUDA, Metal, or ROCm**) that LLM Fit checks for and uses as fallback constants when estimating speed.
* **Community Leaderboard**: A built-in feature showing **practical benchmark results** submitted by real users running the same hardware.

## Step-by-Step Takeaways

1. **Run the command**: Launch LLM Fit with a single command in your terminal (or run it remotely over **SSH** on another Linux device).
2. **Let it scan your machine**: Allow the tool to detect your CPU cores, RAM, GPUs, and acceleration backends automatically.
3. **Review the recommendations**: Look at each model's **composite score**, suggested **quantization level**, and estimated **tokens per second**.
4. **Filter and sort for your task**: Narrow the list by use case (such as **coding**) and sort by factors like **context size** to find the best fit.
5. **Cross-check and tune**: Compare estimates against the **community leaderboard**, and use the **advanced config panel** to adjust speed parameters if needed.

## Hardware Test Snapshot

* **2012 Raspberry Pi (512 MB RAM)** & **Luckfox Pico Ultra W (256 MB RAM)**: Both tiny boards produced unusable results, with the tool recommending massive 400B-parameter models.
* **2015 MacBook Pro (8 GB RAM, Intel Core i5)**: First machine with usable picks—mostly small **8-bit quantized models**, plus a 2-bit quantized **12B model** when filtered for coding.
* **M2 Max MacBook Pro (32 GB unified memory)**: Properly recognized Apple Silicon and recommended **Gemma 4 (12B)** as the top coding model.
* **RTX 5090 Desktop (64 GB DDR5 RAM, Core Ultra 9 285K)**: Scored big models near-perfectly and surfaced options like **Qwen 3.8**, **Gemma 4 (12B)**, and **Kimi K2.7D flash** (when sorted by context size).

## Speaker Corrections & Reality Checks

* **GitHub Fix for High Speed Estimates**: The speaker noted that the **advanced config panel** was added after a GitHub user pointed out that tokens-per-second estimates were coming in too high for certain models.
* **Raspberry Pi Speed Mismatch (800x Off)**: LLM Fit claimed **Falcon H1 Mini** would hit **241 tokens/sec** on the 2012 Raspberry Pi, which the speaker corrected against his own earlier test where it only reached **0.3 tokens/sec**.
* **Not Built for Tiny Dev Boards**: Because both the Raspberry Pi and Luckfox Pico Ultra W recommended **DeepSeek R1 (~400B parameters, 230 GB disk space)**, the speaker clarified that LLM Fit is not meant for tiny embedded development boards.
* **Skepticism on Old Laptop Speeds**: On the 2015 MacBook Pro, the speaker flagged the **40–170 tokens/sec** estimate for small 8-bit models (like **Llama 3**) as likely **too generous**.
* **Model Naming & Personal Pick**: On the M2 Max MacBook Pro, the speaker was unsure why a **DeepSeek R1** listing also had **Qwen** tied to it. On the RTX 5090, he clarified he is not a big fan of Qwen models and would personally choose **Kimi K2.7** instead.
