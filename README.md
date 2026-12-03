<img src="https://github.com/user-attachments/assets/671c0487-b047-410c-8340-0777197155f5" width="320" alt="Yazan Aljabari portfolio banner" />

# Yazan Aljabari

**QA Automation Engineer | AI Agent & LLM Evaluation | Biomedical Engineer**

[LinkedIn](https://www.linkedin.com/in/yazan-aljabari-878202139/) ·
[GitHub](https://github.com/yazanus94-dot)

## About Me

I develop software quality and AI evaluation projects covering web, API,
mobile, performance, and agentic applications. My work demonstrates automation
engineering, test reliability, and reproducible AI evaluation.

My biomedical engineering background supports additional research projects in
ECG, respiratory signals, and scientific machine learning. Synthetic and
benchmark results are labelled as such and are not presented as clinical
validation. I have **not** participated in an official PhysioNet Challenge.

## QA Automation Engineering

### [QA-Software-Testing-Projects](https://github.com/yazanus94-dot/QA-Software-Testing-Projects)

A multi-discipline QA portfolio covering five areas:

- **Web E2E:** Playwright with the Page Object Model, accessibility checks, and
  visual regression.
- **API and data integrity:** Postman/Newman collections plus API-to-database
  consistency checks.
- **Mobile:** Appium Android tests on an emulator.
- **Performance:** k6 scenarios with pytest SLO budget gates.
- **AI/LLM quality:** offline quality and safety tests, Promptfoo evaluations,
  and red-team cases.

The repository is CI-backed; the latest recorded workflow run succeeded.

## AI Agent Testing and LLM Evaluation

### [agent-eval-benchmarking-framework](https://github.com/yazanus94-dot/agent-eval-benchmarking-framework)

A portfolio adaptation of the Apache-2.0
[`harness/harness-evals`](https://github.com/harness/harness-evals) framework.
The core evaluation engine is upstream work by Harness AI and contributors;
the repository adds deterministic QA fixtures, documentation, and provenance
notes. It is **not** presented as independently created.

- Deterministic fixtures for task completion, tool selection and arguments,
  prompt-injection safety labels, and regression baselines.
- Out-of-fold dataset evaluation, baseline comparison, and CI-friendly
  pass/fail thresholds.
- YAML/CLI runner and Python API, with explicit upstream attribution in the
  repository's `UPSTREAM.md`.

The latest recorded CI run on the active feature branch succeeded.

## Performance and Mobile Testing

These are upstream forks used for study and comparison. No independent changes
are claimed unless noted.

- [performance-testing-k6](https://github.com/yazanus94-dot/performance-testing-k6)
  — k6 load, stress, spike, and soak scenarios with thresholds and custom
  metrics. Fork of
  [David101111101/performance-testing-k6](https://github.com/David101111101/performance-testing-k6).
- [MobileAutomationFramework](https://github.com/yazanus94-dot/MobileAutomationFramework)
  — Appium/Pytest mobile framework with the Page Object Model, reporting, and
  data-driven inputs. Fork of
  [rfnshare/MobileAutomationFramework](https://github.com/rfnshare/MobileAutomationFramework).
- [mobilewright](https://github.com/yazanus94-dot/mobilewright) — mobile
  automation framework for iOS and Android. Fork of
  [mobile-next/mobilewright](https://github.com/mobile-next/mobilewright).

## Biomedical Engineering and Scientific ML

### [ecg-physionet-robustness-benchmark](https://github.com/yazanus94-dot/ecg-physionet-robustness-benchmark)

Patient-independent ECG arrhythmia classification with noise-robustness
benchmarking.

- MIT-BIH beats plus NSTDB noise, 0.5–40 Hz filtering, grouped cross-validation,
  and out-of-fold metrics.
- Two graded benchmark tasks with independent graders and adversarial-candidate
  rejection.
- Open scientific decisions (model selection, noise choice, confidence
  intervals) are documented rather than hidden.

### [physiologically-modeled-synthetic-signals-bme](https://github.com/yazanus94-dot/physiologically-modeled-synthetic-signals-bme)

Python work on synthetic ECG/PPG signals, arrhythmia classification, denoising,
and HRV analysis.

- Synthetic signal generation and R-peak detection, with patient-disjoint
  evaluation where real data is used.
- Real MIT-BIH metrics are marked **stale** pending regeneration with licensed
  data; synthetic results are not clinical evidence.

### [SleepPSG-CI](https://github.com/yazanus94-dot/SleepPSG-CI)

A multimodal PSG cognitive-impairment benchmark with explicit data safeguards.

- EEG/ECG/EOG/EMG/respiratory/SpO₂ features over 30 s epochs.
- Leave-one-site-out validation, an age-conditioned metric, and
  patient-cluster bootstrap.
- Synthetic benchmark and safeguards are complete; real EDF validation remains
  pending authorized data.

### [RespiraQA](https://github.com/yazanus94-dot/RespiraQA)

Respiratory-sound classification with explicit dataset provenance and AI QA.

- Acoustic features, patient-level grouped splits, imbalance-aware baselines,
  and robustness probes.
- Synthetic reports carry a clear
  `SYNTHETIC DEMO — not clinical validation` banner.
- Real ICBHI validation remains pending licensed data.

## Upstream Projects and Forks

These repositories are upstream work or forks. They are grouped separately so
that original projects above are not confused with third-party code.

- [deepeval](https://github.com/yazanus94-dot/deepeval) — fork of
  [confident-ai/deepeval](https://github.com/confident-ai/deepeval); no
  independent changes claimed.
- [rag-benchmarking](https://github.com/yazanus94-dot/rag-benchmarking) — fork
  of [aiexponent/rag-benchmarking](https://github.com/aiexponent/rag-benchmarking);
  this fork adds documentation/fork notes only.
- [agentic-qa-platform](https://github.com/yazanus94-dot/agentic-qa-platform) —
  fork of
  [nirmalprojects1988/agentic-qa-platform](https://github.com/nirmalprojects1988/agentic-qa-platform);
  no independent changes claimed.

## Education

- **Master's studies in Information Technology** — Arizona State University
  (ASU Online), ongoing.
- **B.Sc. Biomedical Engineering** — Jordan University of Science and
  Technology, 2018.

## Technical Skills

- **Test automation:** Playwright, Cypress, Selenium, Appium, TestNG, Pytest,
  Postman/Newman.
- **Performance:** k6, load/stress/soak modelling, SLO thresholds.
- **AI evaluation:** LLM-as-judge metrics, deterministic fixtures, baseline
  regression, prompt-injection safety checks, Ollama-based local agents.
- **Languages and data:** Python, TypeScript/JavaScript, Java, SQL, Pandas,
  NumPy, scikit-learn.
- **Engineering:** Git, GitHub Actions, Docker basics, reproducible test
  reporting.

## Contact and Professional Links

- LinkedIn: [yazan-aljabari-878202139](https://www.linkedin.com/in/yazan-aljabari-878202139/)
- GitHub: [@yazanus94-dot](https://github.com/yazanus94-dot)

For project-specific questions, please open an issue on the relevant
repository.
