感谢您的指正！非常抱歉之前的模板完全偏离了项目的真实定位。**Little-sQrt** 实际上是一个非常严谨、生产级的广播级音频响度测量与标准化工具（紧密贴合 ITU-R BS.1770-4 / EBU R128 标准），并且涵盖了 Python 核心引擎、Web 前端以及 VST3 插件的多端实现。
基于您提供的真实 README 内容，为您重新整理并扩充了一份符合 GitHub Wiki 规范、结构清晰且更具专业深度的 **Home.md** 维基主页模板：
# Little-sQrt Wiki
Welcome to the **Little-sQrt** wiki! Little-sQrt is a production-grade Python audio loudness measurement, normalization, and true-peak verification tool built strictly upon **ITU-R BS.1770-4** and **EBU R128** standards.
## 📑 Table of Contents
 1. Overview
 2. Core Architecture & Features
 3. Installation
 4. Command-Line Usage & Examples
 5. Project Structure & Ecosystem
 6. Compliance & Verification Status
## 🔍 Overview
Little-sQrt provides robust loudness processing, multi-channel support, and forensic-grade reporting. While offering a powerful **Python API**, the ecosystem also extends to a **Web frontend (web/)** and **VST3 plugin implementations (Vst3/)**.
## ✨ Core Architecture & Features
 * **BS.1770-4 K-Weighting:** Precise multi-stage filtering strictly adhering to ITU-R BS.1770 specifications.
 * **Loudness Gating:** Energy-domain absolute gating (-70\text{ LUFS}) and relative gating (-10\text{ LU}).
 * **Integrated & Momentary/Short-term:** Broadcast-grade integrated loudness alongside 400\text{ ms} momentary and 3\text{ s} short-term measurements.
 * **EBU LRA:** Loudness Range distribution measurement compliant with EBU Tech 3342.
 * **True-Peak Detection:** 4x interpolated true-peak measurement.
 * **Multi-Channel Support:** Explicit channel weighting for up to 8 channels.
 * **Normalization & Limiting:** LUFS target normalization with configurable true-peak ceilings.
 * **Numba Acceleration:** Optional JIT high-performance execution, with seamless auto-fallback to NumPy/SciPy if unavailable.
 * **Batch Processing:** Multi-process batch execution featuring per-task error isolation.
 * **Deterministic JSON Reports:** Forensic-grade reporting cleanly separating measurement (input properties), render (gain & limiting actions), and verification (final file actual properties).

Below are two paste-ready wiki pages: an updated Home.md (adds a Validation entry to the TOC and a short status blurb) and a new Validation.md page.

---

```markdown
## ✅ Validation

Little sQrt ships with a calibration suite that checks the meter against **independent references only** — closed-form BS.1770-4 formulas, the published 48 kHz filter coefficients, a separately written reference meter, and the EBU Tech 3342 percentile definition. No test uses the tool's own output as its baseline.

**Current status: 15/15 calibration tests passing** on synthetic signals across 44.1/48/96/192 kHz, mono and multichannel, including a true-peak intersample test and an end-to-end file-processing test.

This is **not** a broadcast conformance certification. Official BS.1770/EBU reference vectors have not yet been integrated, and the default 8× output pipeline is not covered end-to-end. See **[Validation](Validation)** for the full test matrix, the closed-form derivations, and the honest list of gaps.
```

---

## 📦 Installation
Clone the repository and install the required dependencies:
```bash
git clone https://github.com/ljrseals-dev/Little-sQrt.git
cd Little-sQrt
python -m pip install -r requirements.txt

```
> **Note:** **Numba** is an optional dependency. If uninstalled or unavailable, the tool will automatically fall back to the NumPy/SciPy backend without breaking execution.
> 
## 🚀 Command-Line Usage & Examples
The core execution interface is managed via littlesqrt.py.
### 1. Basic Normalization (Target -23 LUFS, 24-bit)
```bash
python littlesqrt.py in.wav out.wav --target -23 --bits 24

```
### 2. Podcast Profile (Target -16 LUFS, disabling 8x upsampling)
```bash
python littlesqrt.py in.wav out.wav --target -16 --no-8x

```
 * **Tip:** --no-8x disables output sample rate conversion (48\text{ kHz} \to 384\text{ kHz}, 44.1\text{ kHz} \to 352.8\text{ kHz}), referred to in the project as 8x high-sample-rate PCM output rather than strict DXD.
### 3. Batch Processing with JSON Reports
```bash
python littlesqrt.py --batch list.txt --target -23 --workers 8 --report report.json

```
## 📂 Project Structure & Ecosystem
 * **littlesqrt.py:** The primary Python engine handling parsing, measurement, and rendering logic.
 * **web/:** Web frontend implementation for interactive browser-based workflows.
 * **Vst3/:** VST3 plugin bundle package for DAW integration.
 * **JSON Reports Structure:** Generates predictable telemetry containing:
   * measurement: Raw input stream attributes.
   * render: Applied gain adjustments and limiter behaviors.
   * verification: Post-render verification metrics.
## ✅ Compliance & Verification Status
Little-sQrt is designed as a **production-oriented implementation** rather than a pre-certified standalone broadcaster compliance tool.
Before deploying in mission-critical broadcast environments, users are strongly advised to cross-verify against **BS.1770 / EBU reference test vectors**, focusing on:
 * K-weighting reference vectors
 * Gated integrated loudness reference files
 * LRA reference files
 * True-peak intersample test signals
 * Multi-channel layouts
 * Sample rates (44.1, 48, 88.2, 96, 192\text{ kHz}) and bit depths (PCM16, PCM24, float32)
*Note: The Python and Web implementations have been cross-verified on a -20\text{ dBFS}, 997\text{ Hz} stereo reference signal, maintaining an error margin of under 0.05\text{ LU}.*
如果您需要将此 Wiki 细分为多个子页面（例如独立的 API-Reference.md 或 VST3-Integration.md），请随时告诉我，我将为您进一步拆解编写！
