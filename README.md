# Yazan Aljabari

**Biomedical Engineer | ECG, PPG & EMG Signal Processing | AI Benchmark & Evaluator Development**

[LinkedIn](https://www.linkedin.com/in/yazan-aljabari-878202139/) | [GitHub](https://github.com/yazanus94-dot)

I build reproducible biomedical signal-processing benchmarks and deterministic evaluators. My work covers ECG, PPG, and sEMG preprocessing, noise and artifact handling, synthetic signal generation with ground truth, task authoring, automated scoring, pytest, and GitHub Actions. Synthetic experiments are labelled synthetic and are never presented as clinical validation.

## Three Flagship Projects

### 1. ECG/PPG Signal-Processing Benchmark

[physiologically-modeled-synthetic-signals-bme](https://github.com/yazanus94-dot/physiologically-modeled-synthetic-signals-bme)

Deterministic synthetic ECG/PPG generation, baseline removal, band-pass/notch filtering, Pan-Tompkins-style ECG detection, PPG peak detection, heart-rate estimation, and signal-quality flags.

- **Verified:** 314 tests pass, 1 skipped; evaluator passes all thresholds.
- **Measured:** across 5 seeds per condition and SNR 20/10/0 dB, HR MAE 0.061-0.718 bpm and beat F1 0.9546-1.0000.
- **Clinical data:** a separate real BIDMC PPG/Respiratory experiment covers 3 records (`bidmc01`-`bidmc03`); raw data is never committed and no clinical claim is made.

### 2. Biomedical AI Task Authoring and Deterministic Evaluation

[ecg-physionet-robustness-benchmark](https://github.com/yazanus94-dot/ecg-physionet-robustness-benchmark)

Four authored benchmark tasks (signal quality, heart rate, beat detection, artifact robustness) with task specs, dataset card, evaluation protocol, metric definitions, reference solution, scoring primitives, rubric, and JSON/Markdown reports.

- **Verified:** 151 tests pass, 1 skipped; all four authored tasks pass their rubric.
- **Measured:** task quality accuracy 1.0; HR MAE 0.374 bpm; beat F1 1.0; noisy-signal F1 1.0.
- **Reproducibility:** deterministic fixtures, fixed seeds, CI on Python 3.10-3.12.

### 3. Surface-EMG Onset and Fatigue Benchmark

[emg-onset-benchmark](https://github.com/yazanus94-dot/emg-onset-benchmark)

Original synthetic sEMG benchmark for muscle-activation onset detection and fatigue-feature estimation, with a deterministic signal generator, adaptive envelope detector, Welch median-frequency fatigue features, reference solution, naive baseline, and evaluator.

- **Verified:** 14 tests pass; evaluator passes all thresholds; naive baseline fails at least one requirement.
- **Measured:** activation event F1 0.9281; onset MAE 0.0135 s; fatigue RMSE 0.0853; 36 deterministic signals.
- **Reproducibility:** fixed seeds, pytest, GitHub Actions, task spec, dataset card, and evaluation protocol.

## Technical Skills

- **Biomedical signal processing:** ECG, PPG, sEMG, respiratory signals; baseline removal, band-pass and notch filtering, denoising, rectification, envelope extraction, peak detection, heart-rate estimation, signal-quality assessment.
- **AI benchmark engineering:** task authoring, ground-truth design, reference solutions, deterministic scoring, rubrics, MAE/RMSE/precision/recall/F1, invalid-output handling.
- **Software and reproducibility:** Python, NumPy, SciPy, pandas, scikit-learn, pytest, GitHub Actions, deterministic seeds, CI, JSON/Markdown reports.
- **Quality engineering:** automated testing, edge cases, reproducibility checks, failure-path testing, documentation.

## Scientific Transparency

- Synthetic signals are labelled synthetic.
- Real BIDMC/MIT-BIH/NSTDB experiments are kept separate and raw clinical data is never committed.
- Passing a synthetic benchmark is not clinical validation.

## Education

- Master's studies in Information Technology - Arizona State University (ASU Online)
- B.Sc. Biomedical Engineering - Jordan University of Science and Technology, 2018
