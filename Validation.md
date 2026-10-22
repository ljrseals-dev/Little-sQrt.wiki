Below are two paste-ready wiki pages: an updated Home.md (adds a Validation entry to the TOC and a short status blurb) and a new Validation.md page.

---

Home.md — updated

Replace the existing ## 📚 Table of Contents block and add the validation blurb after the Features section.

```markdown
## 📚 Table of Contents

1. [Overview](#-overview)
2. [Features](#-features)
3. [Installation](#-installation)
4. [Usage Guide](#-usage-guide)
5. [API Reference](#-api-reference)
6. [Validation](#-validation)
7. [Contributing](#-contributing)
```

And add this section immediately after ✨ Features:

```markdown
## ✅ Validation

Little sQrt ships with a calibration suite that checks the meter against **independent references only** — closed-form BS.1770-4 formulas, the published 48 kHz filter coefficients, a separately written reference meter, and the EBU Tech 3342 percentile definition. No test uses the tool's own output as its baseline.

**Current status: 15/15 calibration tests passing** on synthetic signals across 44.1/48/96/192 kHz, mono and multichannel, including a true-peak intersample test and an end-to-end file-processing test.

This is **not** a broadcast conformance certification. Official BS.1770/EBU reference vectors have not yet been integrated, and the default 8× output pipeline is not covered end-to-end. See **[Validation](Validation)** for the full test matrix, the closed-form derivations, and the honest list of gaps.
```

---

Validation.md — new page

```markdown
# Validation & Calibration

This page documents how Little sQrt's measurement path is verified, what the
references are, and — importantly — what is **not** yet covered.

Little sQrt is a production-oriented implementation, not a certified meter.
Before using it for broadcast delivery or certification workflows, verify it
against the BS.1770 / EBU reference test vectors for your specific signal
classes and channel layouts.

---

## Status Summary

| Item | Status |
|---|---|
| Calibration suite (synthetic signals, independent references) | **15 / 15 passing** |
| Sample rates covered by tests | 44.1, 48, 96, 192 kHz |
| Channel configurations covered | mono, stereo, 6-channel (WAV and LFE-last layouts) |
| End-to-end file processing (target hit, verified independently) | passing |
| Official BS.1770 / EBU conformance vectors | **not yet integrated** |
| Default 8× output pipeline (end-to-end) | **not covered** |
| VST3 plugin | **no test coverage** |
| Web frontend | **no test coverage** |

---

## Guiding Principle: Independent References Only

Every assertion in the suite is checked against something that is *not* the
tool's own output. The four reference sources are:

1. **Closed-form BS.1770-4 formulas** — analytic expected loudness for a
   defined test signal.
2. **Published filter coefficients** — BS.1770-4 Tables 1 and 2, transcribed
   directly into the test file.
3. **A separately written reference meter** — an integrated-loudness
   implementation built from those published coefficients, independent of
   `littlesqrt`.
4. **The EBU Tech 3342 definition** — LRA computed from percentiles of the
   short-term distribution, with the relative gate expressed here
   independently.

This matters because a meter that is only checked against itself will agree
with itself no matter how wrong it is.

---

## Closed-Form References

For a 997 Hz sine of peak amplitude `A` in each of `N` unity-weight channels,
BS.1770-4 gives an integrated loudness of:

```

L = -0.691 + 10 * log10( N * (A^2 / 2) * 1.1725 )

```

where `1.1725` is the K-weighting power gain at 997 Hz (`10 ** 0.0691`).

Consequences used as test oracles:

| Signal | Expected |
|---|---|
| Stereo, 997 Hz, −20 dBFS peak per channel | **−20.00 LUFS** |
| Mono, 997 Hz, 0 dBFS peak | **−3.01 LUFS** |
| Single centre channel, −20 dBFS (WAV layout) | **−23.01 LUFS** |
| Single surround channel, −20 dBFS (WAV layout, +1.5 dB) | **−21.52 LUFS** |
| LFE channel (WAV layout) | **−inf** (excluded) |

---

## Test Matrix

### Filter correctness

| Test | Reference | Tolerance |
|---|---|---|
| `test_k_weighting_matches_published_coefficients_at_48k` | Cascaded BS.1770-4 Table 1 + Table 2 coefficients, compared as a combined frequency response over 20 Hz–20 kHz | max deviation < 0.01 dB |

> **Regression note:** v2.0.0 was off by **38 dB** due to a stage-1 `a1` sign
> error. This test exists specifically to catch that class of defect.

### Absolute loudness accuracy

| Test | Reference | Tolerance |
|---|---|---|
| `test_stereo_997hz_minus_20dbfs_reads_minus_20_lufs` | Closed form, at 44.1 / 48 / 96 / 192 kHz | < 0.05 LU |
| `test_mono_full_scale_sine_reads_minus_3_01_lufs` | Closed form | < 0.03 LU |
| `test_integrated_agrees_with_the_independent_meter_on_noise` | Independently written meter on band-limited (150–6000 Hz) noise, 20 s | < 0.02 LU |

### Gating

| Test | Reference | Tolerance |
|---|---|---|
| `test_gating_ignores_silence_and_material_below_the_relative_gate` | Silence appended to a −20 dBFS tone must not shift the result; a −50 dBFS section must be excluded by the relative gate | < 0.15 LU |

### True peak

| Test | Reference | Tolerance |
|---|---|---|
| `test_true_peak_sees_the_intersample_peak` | 12 kHz sine at 45° phase: sample peak is −3.01 dBFS, waveform peak is 0 dBFS. Sample peak must read −3.01 dBFS; 4× interpolated true peak must read 0 dBTP | sample peak < 0.02 dB; true peak < 0.3 dB |

This is the test that distinguishes real intersample peak detection from a
relabelled sample peak.

### Channel layout and weighting

| Test | Reference | Tolerance |
|---|---|---|
| `test_wav_layout_excludes_lfe_and_weights_surrounds` | Closed form per channel: centre unity, LFE excluded, Ls/Rs at +1.5 dB | < 0.05 LU; LFE must return `-inf` |
| `test_lfe_last_layout_reproduces_the_old_assumption` | Same closed forms under the legacy `lfe-last` layout; also asserts `set_layout("nope")` raises `ValueError` | < 0.05 LU |

### Loudness range (EBU Tech 3342)

| Test | Reference | Tolerance |
|---|---|---|
| `test_lra_uses_the_ebu_3342_relative_gate` | Five-part synthetic programme (−23, −33, −48, −23, −62 dBFS); short-term distribution gated at power-mean −20 LU; LRA = P95 − P10 computed in the test itself | < 0.01 LU |
| (same test) | A steady 997 Hz tone must have essentially no range | < 0.1 LU |

### Implementation sanity

| Test | What it checks |
|---|---|
| `test_numpy_block_energy_matches_the_loop_and_is_fast` | Vectorised block-energy path agrees with the loop path to `rtol=1e-10`; 60 s of 2-channel audio at 144 kHz analysed in < 2 s |
| `test_measurement_api_imports_without_soundfile` | DSP/measurement functions do not require `libsndfile`; only `process_one` imports `soundfile` |

### End-to-end processing

| Test | What it checks |
|---|---|
| `test_process_one_hits_the_target_by_an_independent_measurement` | 30 s band-limited noise written as PCM24, processed to −23 LUFS with a −1.0 dBTP ceiling and `--no-8x`; output re-read and measured with the **independent meter**, not the tool's own reading. Asserts sample rate preserved, integrated loudness within 0.1 LU of target, true peak ≤ −1.0 dBTP, and the reported `verification.loudness_error_lu` within 0.1 LU |

---

## Known Limitations

These are stated plainly so the suite is not mistaken for more than it is.

### 1. The 8× output pipeline is not covered end-to-end

The published K-weighting coefficients are defined at 48 kHz. The end-to-end
test therefore runs with `--no-8x`. The default production path — resampling
48 kHz → 384 kHz (or 44.1 kHz → 352.8 kHz), processing, then returning to the
target rate — has **no independent end-to-end validation**.

The 96 kHz and 192 kHz integrated-loudness tests exercise the filter design at
elevated rates, which is necessary but not sufficient: they do not exercise the
resample → process → downsample pipeline itself.

### 2. Official conformance vectors are not integrated

All tests use synthetic signals checked against closed forms. This is the right
choice for unit-level regression, but it is not the same as running the
BS.1770 / EBU reference vectors. Those remain the gold standard for
certification.

### 3. Frontends are untested

The VST3 plugin and the web frontend have no automated coverage. Only the
Python measurement and processing path is validated.

### 4. Edge cases are uncovered

Not currently tested:

- empty input
- input shorter than a 400 ms block
- DC-only signals
- content at or near Nyquist
- NaN / Inf samples
- heavily clipped material
- single-sample files
- batch mode with per-task failures (error isolation is implemented but untested)

### 5. The reference meter is 48 kHz only

The independently written meter is defined at 48 kHz. Other sample rates are
validated against closed-form formulas only, not against a second independent
implementation.

### 6. Test harness caveats

The recorded run executed the suite through a manual harness rather than
`pytest`, and substituted a `wavio`-backed stand-in for `soundfile` (so the
PCM24 encoder was not `libsndfile`). The DSP path and the measurement logic are
unaffected, but the I/O layer in that run differs from a standard `pytest` run
with `soundfile` installed.

---

## Reproducing

```bash
git clone https://github.com/ljrseals-dev/Little-sQrt.git
cd Little-sQrt
python -m pip install -r requirements.txt
python -m pip install pytest scipy numpy
pytest tests/test_calibration.py -v
```

The end-to-end test requires soundfile and is skipped automatically if it is
not installed.

---

Validation Roadmap

Planned work to close the gaps above, roughly in priority order:

1. 8× path coverage — assert closed-loop agreement between --no-8x and
   --8x runs on identical input (expected difference < 0.05 LU), and/or
   compare against K-weighting coefficients scaled to 352.8/384 kHz.
2. Official vectors — integrate the EBU Tech 3341 / 3342 test set and
   promote the relevant synthetic cases to conformance tests.
3. Robustness suite — empty/short/NaN/DC/clipping inputs, plus batch-mode
   failure isolation.
4. Frontend coverage — at minimum, a numeric parity check between the
   Python reference and the VST3/web implementations on the same input.

---

Cross-Implementation Note

The project README states that the Python and Web implementations have been
cross-checked on a −20 dBFS, 997 Hz stereo reference signal and agree to within
0.05 LU. That cross-check is not part of the automated suite described
above and is recorded here as reported, not as verified by this page.

```

---

### Notes on what changed vs. the previous wiki draft

- The earlier `Home.md` draft assumed a **math square-root utility**. That was wrong. This version reflects the actual project: a BS.1770-4 / EBU R128 loudness meter and normaliser.
- The **Validation** entry is now in the TOC, and the status blurb explicitly distinguishes *"passing synthetic-signal calibration"* from *"broadcast conformance"* — that distinction is the whole point of the page.
- The **38 dB regression** is documented as a regression test, not hidden.
- The **`--no-8x`** caveat in the end-to-end test is called out explicitly, because otherwise a reader would reasonably assume the production path is covered.
- The **test harness caveat** (manual runner, `wavio` stand-in) is recorded so the result isn't oversold.

If you want, I can also draft a shorter `README` "Validation" section that links to this wiki page — that's the version most visitors will actually read first.