# Xiangyu Chen (Xavier)

**Computer Science · Data & AI**  
Kowloon, Hong Kong

[+852 5349 5387](tel:+85253495387) · [WhatsApp](https://wa.me/85292862452) · [chanxaviersy@gmail.com](mailto:chanxaviersy@gmail.com)

MSc in Computer Science (Lingnan University, GPA 3.77) and BEng in Computer Science and Technology (South China University of Technology, First Class Honours). I build Python data pipelines and machine learning systems, from enterprise reporting and model validation to sequence models and computer vision.

## 简体中文（中国）

**计算机科学 · 数据与人工智能**  
香港九龙

香港岭南大学计算机科学硕士（GPA 3.77），华南理工大学计算机科学与技术工学学士（一等荣誉）。我主要构建 Python 数据管道与机器学习系统，工作方向涵盖企业级报表、模型验证、序列模型以及计算机视觉。

**关于我**

我关注的不只是模型能不能跑通，而是它**是否真的可信**。为此我做过三类工作：用可复现的评估替代主观判断，把业务规则写成可测试的状态机，以及在系统里明确标出「证据不足」这一状态。这六个作品仓库都遵循同样的原则 —— 有据可查、有据可测。

**开源项目**

- **[MarketAgent](https://github.com/chanxaviersy/MarketAgent)**（2026，硕士毕业论文）—— 多模态新闻智能体，产出事件驱动的交易简报。把信息抽取与可信度评估分离，并按来源层级正确计算信源交叉验证 —— 三家媒体转载同一篇通稿只算作一个信源。召回率 1.000，方向准确率 1.000。
- **[AgentShield](https://github.com/chanxaviersy/AgentShield)**（2025）—— 面向工具调用型 LLM 智能体的提示注入防护。净化检索内容、按任务授权逐次检查工具调用，完全确定性，可回归测试。检测率 1.000，误报率 0.000，效用保留率 1.000。
- **[RegulaRAG](https://github.com/chanxaviersy/RegulaRAG)**（2024）—— 面向金融法规的检索增强问答，带引用与忠实度校验。精确匹配 0.86，F1 0.86，Recall@5 0.98，MRR 0.91，忠实度 1.00。
- **[DocQA](https://github.com/chanxaviersy/DocQA)**（2022）—— 基于 Transformer 的技术文档抽取式问答。答案始终是原文逐字片段，可回溯核对。精确匹配 0.72，Token F1 0.73，检索召回@5 1.00。
- **[PayGuard](https://github.com/chanxaviersy/PayGuard)**（2021）—— 实时支付欺诈检测，串流式特征工程与可解释风险评分。滑动窗口特征库同时服务批量训练与在线打分。按时间切分评估，ROC AUC 0.995。
- **[CampusMart](https://github.com/chanxaviersy/CampusMart)**（2020）—— 面向学生的全栈二手交易平台。订单状态流转在服务端强校验，非法流转返回 `409 Conflict`。
- **[CS Curriculum Roadmap](https://github.com/chanxaviersy/cs-curriculum-roadmap)**（2026）—— 开源的计算机科学自学路线图：9 门核心课、26 门选修课，涵盖 AI、系统、安全、金融与多媒体，并附研究生方向与六个作品项目说明。

**技能**

- **编程：** Python、C++、SQL、HTML/CSS
- **机器学习：** PyTorch、TensorFlow、OpenCV、scikit-learn、NumPy、Pandas、SciPy、梯度提升
- **语言模型与检索：** Hugging Face Transformers、LangChain、LlamaIndex、FAISS、Chroma、BM25、提示工程、OpenAI API
- **LLM 智能体与安全：** 提示注入防护、智能体工具调用授权、对抗性评测、检索增强生成
- **后端与服务化：** FastAPI、Uvicorn、SQLAlchemy、Pydantic、REST API、pytest
- **数据：** PostgreSQL、MySQL、SQLite、Tableau、Excel、Matplotlib、Seaborn、ETL

**语言**

英语（雅思 7.0）· 普通话（母语）· 粤语（流利）

---

## Experience

### Data Analyst / AI Engineer Trainee · UBS
**Hong Kong** · Nov 2025 – Jul 2026

- Built Python data pipelines and model-ingestion workflows for high-frequency data used in internal risk assessment.
- Standardized dataset preprocessing with PyTorch and NumPy, and tightened machine-learning validation so review took less overhead.
- Wrote SQL and Python reporting against enterprise databases, and built Tableau dashboards for risk and operating metrics.
- Worked with engineering teams on data reconciliation, model-validation protocols, and AI governance.

### Data Analyst · Insta360
**Shenzhen, China** · Jul 2023 – Aug 2024

- Built automated cleaning and preprocessing pipelines for 10M+ telemetry and user records, cutting script runtime by 40%.
- Prepared datasets for neural-network benchmarking and production performance dashboards.
- Wrote SQL for operational reporting and executive metrics.

## Projects

### LSTM-Based Financial Time-Series Forecasting
**Lead developer / researcher** · Sep 2024 – Jun 2025 · Mainland China patent pending

End-to-end PyTorch pipeline for sequence preprocessing, multi-layer LSTM training, hyperparameter tuning, and back-testing. Regularization reduced variance in sequential forecasts.

### Instruction Fine-Tuning and Evaluation
**Research project** · Sep 2024 – Jun 2025

Fine-tuning workflows for open-source language models with PyTorch and Hugging Face Transformers. Structured prompts and automated benchmarks for domain question-answering.

### Knowledge-Base Retrieval Augmented Generation
**Developer** · Jan 2025 – Apr 2025

RAG system using LangChain, embedding models, and Chroma/FAISS. Hybrid retrieval (BM25 plus dense search) for semantic document lookup.

### E-commerce Sales Analytics Dashboard
**Personal project** · Jan 2025 – Apr 2025

SQL views and a Tableau dashboard for customer lifetime value, funnel conversion, and category revenue, with multi-dimensional filters for operating reviews.

### Human Fall Behaviour Recognition
**Graduation thesis** · Sep 2022 – Jun 2023

Real-time computer vision system in OpenCV and PyTorch for human motion tracking and anomaly detection. Fine-tuned spatial-temporal features and cut false-positive inferences by 25% under varied lighting.

## Open Source

### [CS Curriculum Roadmap](https://github.com/chanxaviersy/cs-curriculum-roadmap)
**Author** · 2026

An open, self-study roadmap for a full computer science degree: 9 core course slots, 26 electives across AI, systems, security, finance, and multimedia, plus the postgraduate streams and six portfolio project briefs. Built around the HKU BEng(CompSc) and MSc(CompSc) course sequence, but written to apply to any comparable programme. Every course links to open courseware rather than reproducing copyrighted material.

### [MarketAgent](https://github.com/chanxaviersy/MarketAgent)
**Author** · 2026 · MSc capstone

A multimodal news agent that produces event-driven trading briefs. Separates extraction from evaluation: the extractor produces claims, the evidence module weighs them, and the signal generator decides what they mean. Corroboration is counted properly — three outlets carrying one wire report count as one source — and the agent refuses to act on a single-source claim rather than guessing. Recall 1.000 and direction accuracy 1.000 on a benchmark spanning four source tiers and three modalities.

### [AgentShield](https://github.com/chanxaviersy/AgentShield)
**Author** · 2025

A prompt-injection defence for tool-using LLM agents. Sanitises retrieved content, inspects every proposed tool call against the task's authorisation, and combines both into a verdict. Fully deterministic, so it can be regression-tested and its false positive rate measured: detection rate 1.000, false positive rate 0.000, utility retention 1.000.

### [RegulaRAG](https://github.com/chanxaviersy/RegulaRAG)
**Author** · 2024

Retrieval-augmented question answering over financial regulations, with citations and faithfulness checking. Free-text query analysis infers the question's kind and scope, and the retrieved articles are filtered accordingly. Exact match 0.86, F1 0.86, Recall@5 0.98, MRR 0.91, faithfulness 1.00.

### [DocQA](https://github.com/chanxaviersy/DocQA)
**Author** · 2022

Transformer-based extractive question answering over technical documents, with retrieval-augmented reading. A passage retriever narrows the context and the reader answers from the retrieved spans, so every answer can be traced to the text it came from. Exact match 0.72, token F1 0.73, retrieval recall@5 1.00, on a split that keeps whole documents out of both the training and test sets.

### [PayGuard](https://github.com/chanxaviersy/PayGuard)
**Author** · 2021

Real-time payment fraud detection with streaming feature engineering and explainable risk scoring. A sliding-window feature store computes velocity and per-customer deviation signals for both batch training and live scoring, and a calibrated gradient boosting classifier feeds a four-tier decision policy. ROC AUC 0.995 on a chronological split, so the test set is later traffic rather than a random shuffle.

### [CampusMart](https://github.com/chanxaviersy/CampusMart)
**Author** · 2020

A full-stack marketplace service for second-hand trading between students. Order state transitions are validated server-side — skipping a step, changing a completed order, or cancelling a shipped order returns `409 Conflict` — and each test runs against an isolated database so ordering never affects results.

## Education

### MSc in Computer Science · Lingnan University
**New Territories, Hong Kong** · Sep 2024 – Jul 2026 · GPA 3.77 / 4.0

Coursework includes artificial intelligence, machine learning, deep learning, natural language processing, algorithms, database systems, and data visualization.

### Humanities and Social Science Research Program · University of Oxford
**Oxford, United Kingdom** · Jun 2025 – Aug 2025

### BEng in Computer Science and Technology · South China University of Technology
**Guangzhou, China** · Sep 2019 – Jul 2023 · First Class Honours

Concentration in artificial intelligence and pattern recognition.

## Skills

- **Programming:** Python, C++, SQL, HTML/CSS
- **Machine learning:** PyTorch, TensorFlow, OpenCV, scikit-learn, NumPy, Pandas, SciPy, XGBoost-style gradient boosting
- **Language and retrieval:** Hugging Face Transformers, LangChain, LlamaIndex, FAISS, Chroma, BM25, prompt design, OpenAI API
- **LLM agents and security:** prompt-injection defence, agent tool-use authorisation, adversarial benchmarking, retrieval-augmented generation
- **Backend and serving:** FastAPI, Uvicorn, SQLAlchemy, Pydantic, REST APIs, pytest
- **Data:** PostgreSQL, MySQL, SQLite, Tableau, Excel, Matplotlib, Seaborn, ETL
- **Tools:** Git, Linux, Docker, joblib, REST APIs

## Certifications

- Google AI Essentials
- Google Prompting Essentials
- Google Data Analytics Professional Certificate
- Google Advanced Data Analytics Professional Certificate
- Google Business Intelligence Professional Certificate
- Google Cybersecurity Professional Certificate

## Languages

English (IELTS 7.0) · Mandarin (native) · Cantonese (fluent)
