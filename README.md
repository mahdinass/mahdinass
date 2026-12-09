<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Mahdi Nasser, AI Engineer: agents, LLM systems and applied ML"/>
</p>

I build **AI agents and LLM systems that can be checked**, not just demoed: agents that run real experiments, cite their evidence and get tested against honest baselines. M.Sc. student in **Cybernetics & Applied AI** at the University of Stavanger, with industry AI work at **Lyse** and **Petoro**.

[Now building](#now-building) · [Featured](#featured-creature-forge) · [Experience](#experience) · [All projects](#projects) · [LinkedIn](https://www.linkedin.com/in/mahdi-nasser-aa6a0525a/)

| **−54%** | **−61%** | **0/8 → 8/8** | **3/14 → 13/14** | **Top 5** |
|:---:|:---:|:---:|:---:|:---:|
| daily peak-load error at Lyse, on 2.7B hourly meter rows | agent context in PEIS, from ~24k to 9.4k tokens | robot push tests after an agent's redesign | drone detections after retraining my perception pipeline | BatterySwapAI 2026 (team of two) |

## Now building

### [HypoTrek](https://github.com/mahdinass/hypotrek) · an MCP research lab for AI coding agents
**Can Claude Code and Codex do machine learning research without cheating by accident?** HypoTrek is a local MCP server where agents form hypotheses and design experiments, while the lab runs them in a sandbox that never sees the labels, computes every metric itself and settles each hypothesis with a corrected paired test. Every step lands in a signed, hash-chained log.

- **35 MCP tools** over stdio and streamable HTTP, CI on Linux, macOS and Windows, **118 tests**.
- **Multi-agent mode over A2A 1.0:** a deterministic coordinator delegates to separate Claude Code and Codex sessions (researcher and critic), then confirms, replicates and scores the holdout itself.
- **Tamper-evident results:** HMAC-chained SQLite log and Ed25519-signed evidence bundles anyone can verify offline.
- **Two preregistered benchmarks, 160+ agent sessions.** On the regression task, Codex's regret fell from **0.32 to 0.02 RMSE** with HypoTrek. Across all tasks there was **no measurable difference**, and the README reports that result in full.

[Code](https://github.com/mahdinass/hypotrek) · [Benchmarks and validation](https://github.com/mahdinass/hypotrek/blob/main/docs/validation.md)

### [PEIS](https://github.com/mahdinass/personal-evidence-intelligence) · Personal Evidence Intelligence System
**What can I honestly claim, and what is the evidence?** PEIS turns your own documents (CV, course descriptions, project reports) into a searchable evidence base. It extracts claims and numbers, checks them against independent sources, classifies contradictions and lets nothing count as established until the owner confirms it.

- **~21,000 lines of typed Python**, 66 test files, strict mypy, **31 architecture decision records**, CI on Windows and Linux.
- **Bounded agent** with read-only tools (`search_knowledge`, `retrieve_evidence`, `inspect_claim`) behind a quota-aware inference router. In the live smoke test, **18 of 18 cited passages were correct**.
- **Lean agent context:** cut the context per question from ~24,000 tokens, where the agent broke down, to **9,364 at most (7.8k median)**, answering in 3 to 6 tool steps.
- **Offline retrieval with provenance:** BM25, with optional ONNX embeddings. Private data never leaves the machine by default.
- I built an automatic claim verifier in preregistered experiments. It **failed the held-out tests, so v1.0 ships without it** and marks every automatic judgement as unconfirmed.

[Code](https://github.com/mahdinass/personal-evidence-intelligence)

## Featured: Creature Forge

**Can an AI agent figure out why a robot fails and propose a redesign?** I built a MuJoCo lab where NVIDIA Nemotron investigates failures, requests physics experiments and proposes changes that simulation then tests on held-out seeds.

**0/8 → 8/8 push tests passed** in one recorded demo. Across the evaluation, **6 of 12 agent redesigns were verified, against 1 of 12 for matched random edits** (p = 0.031). Built for the Nebius × NVIDIA Global AI Hackathon 2026.

[Watch the demo](https://youtu.be/hPY-_cK5Oow) · [Code](https://github.com/mahdinass/Creature-Forge) · [What was demonstrated, and how strongly](https://github.com/mahdinass/Creature-Forge#what-was-demonstrated-and-how-strongly)

<p align="center">
  <a href="https://youtu.be/hPY-_cK5Oow">
    <img src="https://raw.githubusercontent.com/mahdinass/Creature-Forge/main/docs/assets/before-after-hero.jpg" width="100%" alt="Watch the Creature Forge demo, showing the original and redesigned robots in MuJoCo."/>
  </a>
</p>

## Experience

### Lyse · AI & Data Science, summer 2026
Built Alviss alone, an end-to-end proof of concept in Databricks that turns smart-meter data into forecasts, cost estimates and customer recommendations.

- **Data:** audited **2.7 billion hourly rows from 93,935 meters**, joined with weather (MET Frost API), spot prices, grid tariffs and calendars. Final audit: 320 checks passed, 0 failed.
- **Models:** baselines first, then a global gradient-boosted model in Spark ML (**−15.7% WAPE** against the best baseline). Split the problem into separate heads for daily energy, peak size, peak timing and capacity, which cut **daily peak error by 54%** and lifted the exact capacity tier hit rate from **74% to 91%**.
- **Customer value:** a deterministic cost engine kept outside the model, so price rules change without retraining, plus anomaly detection and what-if scenarios such as shifting load or dropping a capacity tier. Monthly cost error fell **29%**.
- **Talks:** presented Alviss to the team and leadership as a commercial case, and spoke on stage at **ONS 2026** ("The Art of Powering AI").

### Petoro · AI & Digitalisation, 2025 - 2026 (part-time)
Digitalised drilling plans so they can be compared and analysed over time.

- **Pipeline:** a deterministic 15-step Python pipeline that reads drilling-plan PDFs through text, colour, shape and symbol detection plus layout geometry (OpenCV), with **over 95% extraction accuracy** within the evaluated document format.
- **Workflow:** PDFs in SharePoint run through the pipeline on demand or nightly, into Excel and Power BI. Chose rules over ML on purpose, since fixed layouts made reproducibility and traceability the priority.
- **Talks:** gave "Coffee in the Cloud: AI in practice" to the whole company, presented my results company-wide, and pitched the business value of the role to leadership.

## Projects

[View all repositories](https://github.com/mahdinass?tab=repositories)

<details open>
<summary><strong>Agents &amp; LLMs</strong></summary>

- **[HypoTrek](https://github.com/mahdinass/hypotrek)** · MCP and A2A lab where coding agents run auditable ML experiments.
- **[PEIS](https://github.com/mahdinass/personal-evidence-intelligence)** · Evidence base with a bounded, citation-checked agent.
- **[Creature Forge](https://github.com/mahdinass/Creature-Forge)** · LLM agent that diagnoses robot failures and proposes redesigns in MuJoCo.
- **[MusicCRS](https://github.com/mahdinass/MusicCRS)**  
  Conversational music recommender with catalog-grounded search over **47,071 tracks**, feedback-aware ranking and natural-language playlist editing. **530 backend tests.** [Architecture](https://github.com/mahdinass/MusicCRS/blob/main/docs/architecture.md)
- **[FakeTT · Multimodal Misinformation Detection](https://github.com/mahdinass/FakeTT-Multimodal-LLM-Research)**  
  Developed a dynamic few-shot strategy that raised fake-news recall from **66.7% to 75.0%** on a 74-video test split. [Results and trade-offs](https://github.com/mahdinass/FakeTT-Multimodal-LLM-Research#recorded-test-results)
- **[Decoder-Only Transformer](https://github.com/mahdinass/Decoder-Only-Transformer-LLM-standalone)**  
  Character-level Transformer from scratch in PyTorch with causal attention, RMSNorm and KV caching. [Model architecture](https://github.com/mahdinass/Decoder-Only-Transformer-LLM-standalone/blob/main/docs/ARCHITECTURE.md)

</details>

<details>
<summary><strong>Computer vision &amp; robotics</strong></summary>

- **[Drone Flyby](https://github.com/mahdinass/Drone-Flyby-Active-Vision)**  
  Built perception and camera control for our Nordic AI Cup 2026 entry (YOLO11s, DINOv2, tracking). After retraining, matching detections rose from **3/14 to 13/14** in an offline replay at IoU ≥ 0.50. [Pipeline](https://github.com/mahdinass/Drone-Flyby-Active-Vision#from-pixels-to-the-next-view)

</details>

<details>
<summary><strong>Medical imaging &amp; biomedical signals</strong></summary>

- **[MRI Slice Inpainting](https://github.com/mahdinass/mri-inpainting)**  
  Attention U-Net and GAN on 15,120 slices. Refining the generator lowered error inside the mask by **9.2%**.
- **[Dementia Classification from EEG](https://github.com/mahdinass/eeg-dementia-classification)**  
  Riemannian covariance features reached **0.662 macro-F1** against 0.560 for spectral features, across 88 participants.
- **[Explainable Stroke Outcome Prediction](https://github.com/mahdinass/ELE630-Stroke-XAI-Public)**  
  Co-developed 3D CNN and clinical models with Grad-CAM. The **clinical-only baseline won** on the 28-patient internal holdout, reported as is. [Results](https://github.com/mahdinass/ELE630-Stroke-XAI-Public#results-development-versus-final-internal-test)

</details>

<details>
<summary><strong>Machine learning &amp; forecasting</strong></summary>

- **[BatterySwapAI 2026](https://github.com/rabrie10/BatterySwapAI2026-MR)**  
  **Top 5** as a two-person team. Modelled battery degradation from IoT data with a stochastic lifetime model (Wiener process), predicted failure risk at **0.98 ROC-AUC**, and fed the risk scores into CP-SAT scheduling. I built the lifetime model and the scheduling layer. [Case study](https://github.com/rabrie10/BatterySwapAI2026-MR/blob/main/docs/CASE_STUDY.md)

</details>

<details>
<summary><strong>Reinforcement learning</strong></summary>

- **[Scaling Deep RL](https://github.com/mahdinass/ele680-scaling-drl)**  
  **24 Soft Actor-Critic runs of 1M steps each** on HalfCheetah-v5, testing width, depth, normalization and residual connections. [Results](https://github.com/mahdinass/ele680-scaling-drl#results-at-a-glance)

</details>

<details>
<summary><strong>Tools I use</strong></summary>

- **Agents &amp; LLMs:** MCP, A2A, Claude Code, Codex, Gemini, Hugging Face Transformers, LoRA, BM25 and embedding retrieval
- **ML:** PyTorch, scikit-learn, XGBoost, LightGBM, OpenCV, MuJoCo
- **Data:** pandas, NumPy, SciPy, PySpark, Databricks, Delta Lake, SQL, SQLite
- **Engineering:** Python, Docker, GitHub Actions, pytest, mypy, uv, C/C++, MATLAB/Simulink

</details>

---

I care about what happens when models leave the notebook: whether an agent's result came from code that actually ran, and whether a model really beats a simple baseline. Open to roles in **AI engineering, applied ML, LLM and agentic systems, and AI research**.
