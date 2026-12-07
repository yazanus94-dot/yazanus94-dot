<img width="600" alt="Yazan Aljabari — profile banner" src="https://github.com/user-attachments/assets/671c0487-b047-410c-8340-0777197155f5" />

# Yazan Aljabari 👋

**QA Automation Engineer | AI Agent & LLM Evaluation | API, Web & Mobile Testing | Biomedical Engineering**

[LinkedIn](https://www.linkedin.com/in/yazan-aljabari-878202139/) · [GitHub](https://github.com/yazanus94-dot)

I work across **software quality assurance and test automation**, **AI agent testing and LLM
evaluation**, **API / web / mobile automation**, **performance and reliability testing**, and
**biomedical engineering with physiological signal processing**. My projects pair reproducible
test harnesses and real CI evidence with honest, clearly-labelled limits: synthetic experiments
are marked as synthetic and are never presented as clinical validation, and mock-API tests never
claim real provider execution. I have **not** participated in an official PhysioNet Challenge.

## Featured Projects

### 1. [live-ai-agent-testing-framework](https://github.com/yazanus94-dot/live-ai-agent-testing-framework)
Live AI-agent testing framework that executes and evaluates agents for functional correctness, safety, reliability, and regression reporting, with a self-contained QA dashboard.
- **Stack:** Python, FastAPI, pytest, LLM/provider APIs, GitHub Actions
- **Status:** active development; execution/tool-calling hardening is in PR #1 (open, not merged)
- **Evidence:** CI green on Python 3.10 / 3.11 / 3.12; PR #1 reports 35 passing tests (~68% coverage)
- **Demo / docs:** [live dashboard](https://live-ai-agent-testing-framework.vercel.app) · [repository](https://github.com/yazanus94-dot/live-ai-agent-testing-framework)

### 2. [agent-eval-benchmarking-framework](https://github.com/yazanus94-dot/agent-eval-benchmarking-framework)
Portfolio adaptation of Harness AI's [`harness/harness-evals`](https://github.com/harness/harness-evals) AI evaluation framework (Python package `harness-evals`). The upstream project provides the evaluation engine, metric interfaces, and core data model; this repository adds deterministic QA benchmark fixtures, tests, documentation, and provenance improvements.
- **Stack:** Python, pytest, Poetry, LLM-judge providers, Langfuse/OTLP, GitHub Actions
- **Status:** active; benchmark suite in PR #1 and provenance/metadata in PR #2 (both open, not merged; PR #2 builds on PR #1's branch)
- **Evidence:** CI green on Python 3.10 / 3.11 / 3.12; PR #1 CI reports **4,365 passed / 4 skipped** (run `47522205534`)
- **Provenance:** [UPSTREAM.md (PR #2 branch)](https://github.com/yazanus94-dot/agent-eval-benchmarking-framework/blob/chore/professional-portfolio-improvements/UPSTREAM.md) · [upstream `harness/harness-evals`](https://github.com/harness/harness-evals) · [repository README](https://github.com/yazanus94-dot/agent-eval-benchmarking-framework#readme)

### 3. [QA-Software-Testing-Projects](https://github.com/yazanus94-dot/QA-Software-Testing-Projects)
Five QA disciplines in one portfolio: Playwright E2E (POM, accessibility, visual), Postman/Newman + API-to-DB integrity, Appium Android on emulator, k6 + pytest SLO budget gates, and AI/LLM quality & safety.
- **Stack:** Python, Playwright, Postman/Newman, Appium, k6, pytest, Promptfoo, GitHub Actions
- **Status:** complete portfolio
- **Evidence:** `qa-tests` workflow green on `main`; offline AI/LLM suite documented at 46 tests
- **Docs:** [repository README](https://github.com/yazanus94-dot/QA-Software-Testing-Projects#readme)

### 4. [python-playwright-ui-automation](https://github.com/yazanus94-dot/python-playwright-ui-automation)
Python Playwright UI automation framework using pytest and the Page Object Model, with Allure reporting, cross-browser testing, Docker, and GitHub Actions.
- **Stack:** Python, Playwright, pytest, Allure, Docker, GitHub Actions
- **Status:** complete framework
- **Evidence:** `Playwright UI Tests` workflow green on `main`
- **Docs:** [repository README](https://github.com/yazanus94-dot/python-playwright-ui-automation#readme)

### 5. [python-api-test-automation-framework](https://github.com/yazanus94-dot/python-api-test-automation-framework)
Professional Python API automation framework exercising a FastAPI service with pytest and Requests, JWT authentication, SQLite, contract testing, and CI/CD.
- **Stack:** Python, FastAPI, pytest, Requests, JWT, SQLite, Docker, GitHub Actions
- **Status:** complete framework
- **Evidence:** `API Automation CI` workflow green on `main`
- **Docs:** [repository README](https://github.com/yazanus94-dot/python-api-test-automation-framework#readme)

### 6. [physiologically-modeled-synthetic-signals-bme](https://github.com/yazanus94-dot/physiologically-modeled-synthetic-signals-bme)
Synthetic ECG/PPG signal portfolio: R-peak detection, AAMI arrhythmia classification, ECG denoising, and HRV analysis with patient-independent validation.
- **Stack:** Python, NumPy/SciPy, scikit-learn, pytest, GitHub Actions
- **Status:** synthetic pipelines complete; real MIT-BIH metrics marked **stale** pending regeneration with licensed data
- **Evidence:** 285 tests pass; CI green on `main` (per repository docs)
- **Docs:** [results status](https://github.com/yazanus94-dot/physiologically-modeled-synthetic-signals-bme/blob/main/project-1-ecg-arrhythmia/RESULTS_STATUS.md) · [denoising task](https://github.com/yazanus94-dot/physiologically-modeled-synthetic-signals-bme/blob/main/benchmark-tasks/mitbih_nstdb_denoising_benchmark/TASK.md)
- **Note:** synthetic and MIT-BIH experiments only; **no clinical validation**.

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

- **QA automation and testing:** pytest, Playwright, Selenium, Appium, Cypress, TestNG, Page Object Model, Allure, GitHub Actions
- **API and web testing:** FastAPI, Requests, Postman/Newman, contract testing, JWT authentication, SQLite, Playwright
- **Mobile and performance testing:** Appium, k6, Apache JMeter, mobilewright
- **AI agent and LLM evaluation:** LLM-as-judge metrics, deterministic benchmark fixtures, prompt-injection and safety checks, RAG evaluation, Langfuse/OTLP, Promptfoo
- **Programming and development tools:** Python, NumPy/SciPy, scikit-learn, Pandas, TypeScript/JavaScript, Java, SQL, Git, GitHub Actions, Docker, Poetry

## Biomedical Engineering & Physiological Signal Processing

These projects apply reproducible signal processing and ML evaluation to biomedical data, with
patient-independent validation and explicit provenance.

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
