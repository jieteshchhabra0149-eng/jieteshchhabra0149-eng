# Jietesh Chhabra

**AI & Machine Learning Engineering student at B.M.S. College of Engineering · 2028**

Python • SQL • machine learning • deep learning • Java

I'm exploring reproducible machine learning, trustworthy evaluation, and software engineering. The projects below are AI-assisted learning and portfolio work; each links to its implementation and documented limitations.

## Machine learning projects

| Project | What it explores | Recorded evaluation |
| --- | --- | --- |
| [AirCast ML](https://github.com/jieteshchhabra0149-eng/aircast-ml) | PM2.5 time-series forecasting across 12 Beijing monitoring sites: baselines, gradient boosting, GRU-attention and a compact Transformer | 24-hour gradient-boosting MAE 10.4% lower than persistence on the chronological test set; [main CI](https://github.com/jieteshchhabra0149-eng/aircast-ml/actions/runs/51732141122) |
| [BeanMask ML](https://github.com/jieteshchhabra0149-eng/beanmask-ml) | Robust tabular classification with simulated missing features | 88.37% vs 61.01% accuracy at 50% simulated missingness; [14 tests](https://github.com/jieteshchhabra0149-eng/beanmask-ml/actions/runs/51966562363) |
| [SMS Shield ML](https://github.com/jieteshchhabra0149-eng/sms-shield-ml) | Spam classification with disjoint template groups and word/character features | Test macro-F1 0.9414 vs 0.9255 for the word-only model; [23 tests](https://github.com/jieteshchhabra0149-eng/sms-shield-ml/actions/runs/51966331502) |
| [SensorSentry ML](https://github.com/jieteshchhabra0149-eng/sensorsentry-ml) | Chronological anomaly-detection experiment with synthetic sensor faults | Gradient boosting AP 0.410 vs 0.333, but worse thresholded F1 and more false alarms; [15 tests](https://github.com/jieteshchhabra0149-eng/sensorsentry-ml/actions/runs/51966768199) |
| [Model Reliability Lab](https://github.com/jieteshchhabra0149-eng/model-reliability-lab) | Drift, threshold, calibration and abstention diagnostics on 900 fictional records | [23 passing tests and byte-identical reproduction](https://github.com/jieteshchhabra0149-eng/model-reliability-lab/actions/runs/52043686667); educational synthetic example, not field validation |

These are documented benchmarks, not field-validated products. Simulated missing values and faults are labeled as such.

## Applications and demos

- **[SplitLeak Audit](https://github.com/jieteshchhabra0149-eng/splitleak-audit)** — browser-only CSV audit for exact normalized-text overlap and cross-split label disagreements. The fictional 12-row example reports 3 shared unique texts and 2 disagreements; it does not detect paraphrases or prove leakage. [15 test groups passed on main](https://github.com/jieteshchhabra0149-eng/splitleak-audit/actions/runs/52732386651) · [Try the live Hugging Face demo](https://huggingface.co/spaces/jietesh/splitleak-audit). AI-assisted learning project.
- **[NexusChat](https://github.com/jieteshchhabra0149-eng/multi-threaded-java-chat-application)** — Java 21, Spring Boot and WebSockets. Multiple chat rooms, typing indicators and in-memory history; [main-branch Java CI passed](https://github.com/jieteshchhabra0149-eng/multi-threaded-java-chat-application/actions/runs/51795913624). Further improvements are on review branches.
- **[Optical Digits Robust MLP](https://huggingface.co/jietesh/optical-digits-robust-mlp)** — reproducible classification of 8×8 optical digit feature vectors; 97.22% clean evaluation and 91.42% under simulated combined corruption. Not a raw-camera OCR service. [Try the interactive browser demo](https://huggingface.co/spaces/jietesh/optical-digits-interactive) — draw a normalized bitmap, inspect the occupancy map, and classify locally on your device. [See the one-cell shift failure demonstration](https://www.youtube.com/watch?v=fyOYDjLj4Ao): an illustrative synthetic digit changes its prediction from 3 to 5; a high model score is not a reliability guarantee.
- **[AIBE Operations Showcase](https://aibe-operations-showcase.leanoak18.chatgpt.site/)** — interactive CSV quality auditing with fictional data; no customer data or payment collection.

## Currently learning

- Statistical modeling and leakage-safe evaluation
- Reliable Python ML pipelines, tests and documentation
- Real-time Java applications and concurrency
- Scientific Python and open-source contribution practices

[LinkedIn](https://www.linkedin.com/in/jietesh-chhabra-7441b6396/) · [Hugging Face](https://huggingface.co/jietesh)
