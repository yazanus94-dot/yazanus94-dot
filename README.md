<img width="600" alt="Yazan Aljabari — profile banner" src="https://github.com/user-attachments/assets/671c0487-b047-410c-8340-0777197155f5" />

# Yazan Aljabari 👋

**Biomedical Signal Processing Engineer | ECG, PPG, EMG & Physiological AI Benchmark Design**

[LinkedIn](https://www.linkedin.com/in/yazan-aljabari-878202139/) · [GitHub](https://github.com/yazanus94-dot)

I design reproducible physiological signal-processing benchmarks and deterministic evaluators for ECG, PPG, EMG, and respiratory signals. My work pairs real CI evidence with honest, clearly-labelled limits: synthetic experiments are marked synthetic and are never presented as clinical validation, and real-data results are reported only where licensed data was actually used. I have **not** participated in an official PhysioNet Challenge.

## Featured Projects

### 1. [ecg-physionet-robustness-benchmark](https://github.com/yazanus94-dot/ecg-physionet-robustness-benchmark)
ECG-ROBUST: patient-independent ECG arrhythmia classification and noise-robustness benchmark built on PhysioNet MIT-BIH/NSTDB recordings. AAMI-categorized heartbeat classification with patient-independent 5-fold CV, noise-robustness sweeps, and two graded benchmark tasks.
- **Stack:** Python, NumPy/SciPy, pandas, scikit-learn, wfdb, pytest, GitHub Actions
- **Status:** complete; CI green; v1.0.0 release
- **Evidence:** measured results in `reports/results/`; all task graders PASS

### 2. [Physionet-ECG-AF-Classifier](https://github.com/yazanus94-dot/Physionet-ECG-AF-Classifier)
ECG atrial-fibrillation classifier pipeline following the PhysioNet/CinC Challenge 2017 task. Signal preprocessing, R-peak detection, HRV/spectral features, and class-balanced Random Forest evaluation. Synthetic demo data honestly disclosed; real-data loader provided for licensed PhysioNet recordings.
- **Stack:** Python, NumPy/SciPy, scikit-learn, pytest, GitHub Actions
- **Status:** complete; CI green; synthetic demo verified offline

### 3. [RespiraQA](https://github.com/yazanus94-dot/RespiraQA)
Respiratory sound classification and AI quality assurance pipeline. Validated audio preprocessing, annotated respiratory-cycle extraction, feature extraction, patient-independent splits, and robustness testing on committed synthetic fixtures.
- **Stack:** Python, NumPy/SciPy, librosa, SoundFile, scikit-learn, pytest, GitHub Actions
- **Status:** complete; CI green on Python 3.12; synthetic fixtures only

## Additional QA & AI Engineering Projects

- [AI-Testing-QA](https://github.com/yazanus94-dot/AI-Testing-QA) — LLM output validation, dataset/annotation QC, RLHF evaluation, RAG groundedness & citation QA, and prompt robustness/regression QA with reports, tests, and CI.
- [LLM_Data-Annotation_Projects](https://github.com/yazanus94-dot/LLM_Data-Annotation_Projects) — LLM output test harness with auto-filed defect reports, annotation-quality audit toolkit, and RLHF error analysis taxonomy.
- [RLHF-Preference-Data-QA](https://github.com/yazanus94-dot/RLHF-Preference-Data-QA) — LLM response evaluation harness and RLHF preference-data auditor (position/verbosity bias, per-annotator agreement).
- [mcp-tool-security-reliability-framework](https://github.com/yazanus94-dot/mcp-tool-security-reliability-framework) — MCP tool-calling security and reliability testing framework adapted from Cisco AI Defense's [`mcp-scanner`](https://github.com/cisco-ai-defense/mcp-scanner). It audits MCP servers, tools, prompts, and resources for prompt injection, tool poisoning, and unsafe behavior. Portfolio additions include reliability checks, FastAPI/Vercel demo packaging, and documentation; the upstream scanning engines remain Cisco AI Defense work.
- [deepeval-llm-evaluation-portfolio](https://github.com/yazanus94-dot/deepeval-llm-evaluation-portfolio) — original LLM evaluation and RAG testing portfolio built on DeepEval.

## Mobile Test Automation

- [MobileAutomationFramework](https://github.com/yazanus94-dot/MobileAutomationFramework) — Appium-based mobile test automation framework in Python with pytest, Page Object Model, HTML/Allure reporting, failure screenshots, data-driven Excel inputs, and Jenkins integration. Fork of [rfnshare/MobileAutomationFramework](https://github.com/rfnshare/MobileAutomationFramework).
- [mobilewright](https://github.com/yazanus94-dot/mobilewright) — mobile automation and testing framework for iOS and Android, inspired by Playwright, with CLI, MCP, and cloud device-provider support. Fork of [mobile-next/mobilewright](https://github.com/mobile-next/mobilewright).

## Performance & Load Testing

- [dummyjson-jmeter-performance-portfolio](https://github.com/yazanus94-dot/dummyjson-jmeter-performance-portfolio) — Apache JMeter API performance portfolio for the public DummyJSON API with assertions, JTL results, and a generated HTML dashboard.
- [performance-testing-k6](https://github.com/yazanus94-dot/performance-testing-k6) — k6 performance testing covering load, stress, spike, and soak scenarios with custom metrics and thresholds. Fork of [David101111101/performance-testing-k6](https://github.com/David101111101/performance-testing-k6).
- [agentic-perf-k6](https://github.com/yazanus94-dot/agentic-perf-k6) — agentic k6 + TypeScript performance testing for Grafana QuickPizza with GitHub Actions.

## Agentic QA & Upstream Forks

- **[agentic-qa-platform](https://github.com/yazanus94-dot/agentic-qa-platform)** — Jira-to-Playwright test generation using Gemini, LangGraph, Pydantic, human approval gates, and pytest. **Fork of [nirmalprojects1988/agentic-qa-platform](https://github.com/nirmalprojects1988/agentic-qa-platform)** with original author attribution preserved.
- **[deepeval](https://github.com/yazanus94-dot/deepeval)** — **Fork of [confident-ai/deepeval](https://github.com/confident-ai/deepeval)**, the LLM evaluation framework; upstream attribution preserved and not presented as original work.
- **[rag-benchmarking](https://github.com/yazanus94-dot/rag-benchmarking)** — framework-agnostic RAG/agentic-AI evaluation harness (faithfulness, agentic metrics, EU AI Act Article 15 accuracy evidence). Fork of [aiexponent/rag-benchmarking](https://github.com/aiexponent/rag-benchmarking); upstream attribution preserved.

## Technical Skills

- **Biomedical signal processing:** ECG, PPG, EMG, respiratory sounds, filtering, denoising, artifact handling, signal-quality assessment, synthetic signal generation, ground-truth annotation
- **Benchmark development:** task authoring, reference solutions, deterministic scoring, automated grading, reproducible testing, pytest
- **QA automation and testing:** pytest, Playwright, Selenium, Appium, Cypress, TestNG, Page Object Model, Allure, GitHub Actions
- **API and web testing:** FastAPI, Requests, Postman/Newman, contract testing, JWT authentication, SQLite, Playwright
- **Mobile and performance testing:** Appium, k6, Apache JMeter, mobilewright
- **AI agent and LLM evaluation:** LLM-as-judge metrics, deterministic benchmark fixtures, prompt-injection and safety checks, RAG evaluation, Langfuse/OTLP, Promptfoo
- **Programming and development tools:** Python, NumPy/SciPy, scikit-learn, Pandas, TypeScript/JavaScript, Java, SQL, Git, GitHub Actions, Docker, Poetry

## Biomedical Engineering & Physiological Signal Processing

These projects apply reproducible signal processing and ML evaluation to biomedical data, with patient-independent validation and explicit provenance.

- [ecg-physionet-robustness-benchmark](https://github.com/yazanus94-dot/ecg-physionet-robustness-benchmark) — patient-independent ECG arrhythmia classification with noise robustness and two graded benchmark tasks.
- [SleepPSG-CI](https://github.com/yazanus94-dot/SleepPSG-CI) — multimodal PSG cognitive-impairment benchmark with authorized-data safeguards.
- [RespiraQA](https://github.com/yazanus94-dot/RespiraQA) — respiratory-sound classification and AI QA with explicit dataset provenance.
- [Physionet-ECG-AF-Classifier](https://github.com/yazanus94-dot/Physionet-ECG-AF-Classifier) — ECG atrial-fibrillation classifier built on PhysioNet recordings: preprocessing, feature extraction, and evaluated classification.
- [coronary-stent-cfd](https://github.com/yazanus94-dot/coronary-stent-cfd) — hemodynamics of a stenosed coronary artery and stent effect, with an in-house finite-volume solver and validation cases.

> **Scientific accuracy note:** synthetic experiments are labelled synthetic; they are **not**
> clinical validation. Real-data results are reported only where licensed data was actually used,
> and pending real-data validation is stated explicitly. I have not participated in an official
> PhysioNet Challenge.

## Education

- Master's studies in Information Technology — Arizona State University (ASU Online).
- B.Sc. Biomedical Engineering — Jordan University of Science and Technology, 2018.

## Languages

Arabic — Native · English — Professional working proficiency · German — Basic knowledge
