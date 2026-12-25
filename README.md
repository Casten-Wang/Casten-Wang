<!-- ============================================================
     Casten-Wang · GitHub Profile
     Palette: violet #7C3AED · fuchsia #C026D3 · cyan #64FFDA
     Self-hosted vector assets in ./assets/ for instant load & zero broken images.
     ============================================================ -->

<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="Casten Wang — ML Systems · Edge Inference · GPU / NPU Kernels" />
</div>

<br/>

## About Me

I'm an M.S. student at **USTC** focused on **ML systems**, **edge & heterogeneous inference**, and **GPU / NPU kernel optimization**. I enjoy tracing performance from model computation graphs down to memory access patterns and instruction pipelines, then validating end-to-end gains on real silicon.

- 🦀 &nbsp;Building zero-Python-overhead **Rust-native inference runtimes** around **[infinigence/ApxInf](https://github.com/infinigence/ApxInf)** for speech (**ASR / TTS**), **LLMs**, and multimodal / embodied workloads
- ⚡ &nbsp;Engineering compute- and memory-bound kernels, low-bit quantization (**BF16 / FP8 / INT8 / Q4**), **CUDA Graphs**, and zero-copy weight loading
- 🌱 &nbsp;Exploring prefill-decode disaggregation, speculative decoding, and unified-memory operator tuning across heterogeneous accelerators
- 📐 &nbsp;Methodology: **profile → isolate → optimize → verify numerical parity → benchmark**

## Featured Open Source

<table>
  <tr>
    <td>
      <a href="https://github.com/infinigence/ApxInf"><b>infinigence/ApxInf</b></a>
      &nbsp;·&nbsp;
      <i>Rust-Native Edge &amp; Heterogeneous Inference Engine</i>
      <br/><br/>
      <ul>
        <li><b>Native Speech &amp; Audio Pipelines:</b> Built pure Rust + custom CUDA end-to-end runtimes for speech recognition (ASR) and speech synthesis (TTS) — spanning frontend feature extraction, audio towers, autoregressive decoding, and neural vocoders without Python runtime overhead.</li>
        <li><b>Heterogeneous Silicon Backends:</b> Extended low-bit quantized inference across edge GPUs (NVIDIA Jetson <code>sm_87</code>) and mobile NPUs (Qualcomm Snapdragon <code>Hexagon HTP</code>), alongside core GEMM / RoPE kernel parity and throughput optimizations.</li>
      </ul>
    </td>
  </tr>
</table>

## Hardware & Kernel Targets

| Architecture | Target Silicon | Core Focus |
| :--- | :--- | :--- |
| **NVIDIA CUDA** | Data Center GPUs · Jetson Thor & Orin (`sm_87`) | Custom CUDA kernels, CUDA Graphs, `BF16` / `FP8` / `INT8` quantization, native speech & LLM runtimes |
| **AMD ROCm / HIP** | Radeon 8060S · `gfx1151` (RDNA 3.5 UMA) | Unified-memory bandwidth utilization, memory-bound operators, kernel profiling & autotuning |
| **Mobile & Edge NPU** | Qualcomm Snapdragon `Hexagon HTP` | Low-bit (`Q4` / `INT8`) quantized on-device inference & heterogeneous backend integration |

## Toolbox

<p>
  <img alt="Rust"        src="https://img.shields.io/badge/Rust-111827?style=for-the-badge&logo=rust&logoColor=64FFDA" />
  <img alt="C++"         src="https://img.shields.io/badge/C%2B%2B-111827?style=for-the-badge&logo=cplusplus&logoColor=64FFDA" />
  <img alt="CUDA"        src="https://img.shields.io/badge/CUDA-111827?style=for-the-badge&logo=nvidia&logoColor=64FFDA" />
  <img alt="HIP / ROCm"  src="https://img.shields.io/badge/HIP%20%2F%20ROCm-111827?style=for-the-badge&logo=amd&logoColor=C084FC" />
  <img alt="Hexagon HTP" src="https://img.shields.io/badge/Hexagon%20HTP-111827?style=for-the-badge&logo=qualcomm&logoColor=38BDF8" />
  <img alt="Python"      src="https://img.shields.io/badge/Python-111827?style=for-the-badge&logo=python&logoColor=A78BFA" />
  <img alt="ApxInf"      src="https://img.shields.io/badge/ApxInf-1E1B4B?style=for-the-badge&logo=lightning&logoColor=64FFDA" />
  <img alt="vLLM"        src="https://img.shields.io/badge/vLLM-111827?style=for-the-badge&logo=databricks&logoColor=A78BFA" />
  <img alt="llama.cpp"   src="https://img.shields.io/badge/llama.cpp-111827?style=for-the-badge&logo=github&logoColor=64FFDA" />
</p>

<br/>

<div align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
  <br/>
  <sub><i>Measure first. Optimize what matters — backed by reproducible benchmarks on real hardware.</i></sub>
</div>
