<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Mahdi Nasser — Applied AI and Engineering"/>
</p>

I build and evaluate AI systems for robotics, vision and biomedical signals. I’m pursuing an **M.Sc. in Cybernetics & Applied AI** at the University of Stavanger, after a bachelor’s in **Electronics & Automation**.

[Projects](#projects) · [Experience](#experience) · [Current work](#current-work) · [LinkedIn](https://www.linkedin.com/in/mahdi-nasser-aa6a0525a/) · [Email](mailto:mbnasser60@gmail.com)

## Featured project · Creature Forge

**Can an AI agent figure out why a robot fails and propose a redesign?** I built a MuJoCo lab where NVIDIA Nemotron investigates failures, requests physics experiments and proposes changes for simulation to test.

**0/8 → 8/8 push tests passed** in one recorded demo, with separate test seeds for the original robot and the redesign.

[Watch the demo](https://youtu.be/hPY-_cK5Oow) · [Explore the code](https://github.com/mahdinass/Creature-Forge) · [Evaluation details](https://github.com/mahdinass/Creature-Forge#what-was-demonstrated-and-how-strongly)

<p align="center">
  <a href="https://youtu.be/hPY-_cK5Oow">
    <img src="https://raw.githubusercontent.com/mahdinass/Creature-Forge/main/docs/assets/before-after-hero.jpg" width="100%" alt="Watch the Creature Forge demo, showing the original and redesigned robots in MuJoCo."/>
  </a>
</p>

## Projects

Open a topic to explore the portfolio. [View all GitHub repositories](https://github.com/mahdinass?tab=repositories).

<details open>
<summary><strong>Medical imaging &amp; biomedical signals</strong></summary>

- **[MRI Slice Inpainting](https://github.com/mahdinass/mri-inpainting)**  
  Reconstructed simulated gaps in T1-weighted MRI slices. Refining the generator lowered error inside the mask by **9.2%** on the same validation split.
- **[Dementia Group Classification from EEG](https://github.com/mahdinass/eeg-dementia-classification)**  
  Compared resting-state EEG features. A linear SVM using spatial covariance reached **0.662 macro-F1** in grouped cross-validation across 88 participants.
- **[Explainable Stroke Outcome Prediction](https://github.com/mahdinass/ELE630-Stroke-XAI-Public)**  
  Co-developed CT and clinical models for 90-day outcomes. The **clinical-only baseline had the highest AUROC** on the 28-patient internal holdout. [Results](https://github.com/mahdinass/ELE630-Stroke-XAI-Public#results-development-versus-final-internal-test)

</details>

<details>
<summary><strong>Robotics &amp; computer vision</strong></summary>

- **[Creature Forge](https://github.com/mahdinass/Creature-Forge)**  
  LLM-guided robot failure analysis and redesign in MuJoCo.
- **[Drone Flyby](https://github.com/mahdinass/Drone-Flyby-Active-Vision)**  
  Built perception and camera control for our Nordic AI Cup entry. After retraining, matching detections rose from **3/14 to 13/14** in an offline replay at IoU ≥ 0.50. [Pipeline](https://github.com/mahdinass/Drone-Flyby-Active-Vision#from-pixels-to-the-next-view)

</details>

<details>
<summary><strong>Agents &amp; LLMs</strong></summary>

- **[MusicCRS](https://github.com/mahdinass/MusicCRS)**  
  Built a recommender with catalog-grounded search, feedback-aware ranking and natural-language playlist controls. [Architecture](https://github.com/mahdinass/MusicCRS/blob/main/docs/architecture.md)
- **[Decoder-Only Transformer LLM](https://github.com/mahdinass/Decoder-Only-Transformer-LLM-standalone)**  
  Built a character-level Transformer in PyTorch with causal attention, RMSNorm and KV caching. [Model architecture](https://github.com/mahdinass/Decoder-Only-Transformer-LLM-standalone/blob/main/docs/ARCHITECTURE.md)
- **[FakeTT · Multimodal Misinformation Detection](https://github.com/mahdinass/FakeTT-Multimodal-LLM-Research)**  
  Led text baselines and data audits, and developed a few-shot strategy that raised fake-news recall from **66.7% to 75.0%** on a 74-video test split. [Results and trade-offs](https://github.com/mahdinass/FakeTT-Multimodal-LLM-Research#recorded-test-results)

</details>

<details>
<summary><strong>Reinforcement learning &amp; optimization</strong></summary>

- **[Scaling Deep RL](https://github.com/mahdinass/ele680-scaling-drl)**  
  Compared **8 Soft Actor-Critic network architectures across 24 runs** on HalfCheetah-v5. [Results](https://github.com/mahdinass/ele680-scaling-drl#results-at-a-glance)
- **[BatterySwapAI 2026](https://github.com/rabrie10/BatterySwapAI2026-MR)**  
  Finished **top 5** as a two-person team. Modelled battery degradation from about 8 million IoT measurements and used failure-risk predictions for scheduling and routing. [Case study](https://github.com/rabrie10/BatterySwapAI2026-MR/blob/main/docs/CASE_STUDY.md)

</details>

## Experience

- **Lyse Energi · AI & Data Science Intern**  
  Built an electricity forecasting and energy insights prototype using a feature pipeline with approximately **2.7 billion hourly records**.
- **Petoro · AI & Digitalisation Intern**  
  Built a Python pipeline that extracted structured operational data from drilling-plan PDFs using document layout, geometry and image processing.

<details>
<summary><strong>Tools I use</strong></summary>

- **ML:** PyTorch, scikit-learn, Transformers, Hugging Face, OpenCV
- **Data:** NumPy, Pandas, PySpark, Databricks
- **Engineering:** Python, C/C++, MATLAB/Simulink

</details>

## Current work

**PEIS** is an evidence-investigation agent in development. It traces claims back to technical sources, flags contradictions and reports when the available evidence is insufficient.

I’m interested in how models behave when they leave the notebook, from testing a robot under new conditions to checking whether a medical model beats a simple baseline.
