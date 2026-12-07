<h1 align="center">Ardhi Gagan</h1>

<p align="center">
  <b>AI Engineer · Full Stack Developer · ML Researcher</b><br/>
  Final-year B.Tech CSE at KIIT University, Bhubaneswar, India
</p>

<p align="center">
  <a href="https://ardhigagan.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white"/></a>
  <a href="https://linkedin.com/in/ardhigagan"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:agagan2005@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>
  <a href="https://leetcode.com/ardhigagan"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CGPA-9.30%2F10-6D28D9?style=flat-square"/>
  <img src="https://img.shields.io/badge/Batch-2023--2027-6D28D9?style=flat-square"/>
  <img src="https://img.shields.io/badge/Status-Open%20to%20Internships%20%2F%20Entry--Level-16A34A?style=flat-square"/>
</p>

---

## At a Glance

I build production-grade AI systems, from fine-tuning transformers and designing RAG pipelines to medical image analysis and full-stack products with real users. I care about measurable outcomes and systems that hold up beyond the demo.

|  |  |
|---|---|
| **Focus** | AI Engineering · Full Stack Development · ML Research |
| **Strengths** | LLM systems, RAG pipelines, computer vision, explainable AI, data engineering |
| **Impact** | ~60% faster contract review (LegalLens) · 92.17% Dice on retinal segmentation · Top 50 nationally at SIH 2025 |
| **Open to** | AI/ML internships · Software engineering · Data science · Full stack · GenAI engineering |

---

## Experience

**Virtual Intern, Cisco Networking Academy** · Remote · Jun 2026 - Aug 2026

- Configured VLANs, inter-VLAN routing, OSPF, ACLs and NAT, working with network security, IPv4/IPv6 addressing and network troubleshooting.
- Developed a Python-based diagnostic script to identify and troubleshoot network configuration issues across multi-device topologies.
- Completed additional coursework in Python Essentials, Introduction to Modern AI and Apply AI: Analyze Customer Reviews.

**Data Science & Analytics Intern, Amdox Technologies** · Remote · Nov 2025 - Feb 2026

- Supported data collection, cleaning and preprocessing workflows, contributing to the development and debugging of machine learning models for business use cases.
- Collaborated with product and engineering teams to translate data requirements into actionable analysis through sprint planning and daily stand-ups.
- Contributed to data pipeline automation, technical documentation and project tracking under the guidance of senior data scientists and analysts.

---

## Projects at a Glance

| Project | What it does | Stack | Outcome |
|---|---|---|---|
| **[TRAVELMAiT](https://github.com/anshhh1101/TravelMAiT-V2.git)** | AI travel platform for Odisha with a RAG-powered assistant | React, Flask, MongoDB, ChromaDB, LLaMA-3.3-70B | Top 50 nationally, SIH 2025 |
| **[LegalLens v2.0](https://github.com/ardhigagan/LegalLens_v2.0.git)** | NLP contract analysis with clause-level risk scoring | LangChain, FAISS, Legal-BERT, LoRA, BART | ~60% less review time |
| **[Optic Disc Detection](https://github.com/ardhigagan/Optic-Disc-Detection.git)** | Retinal optic disc segmentation, deep learning vs. unsupervised | U-Net, OpenCV, K-Means, DBSCAN | 92.17% Mean Dice · paper in progress |
| **[Skin Lesion Classification](https://github.com/ardhigagan/AI-BASED-SKIN-LESION-CLASSIFICATION-WITH-EXPLAINABILITY.git)** | 7-class lesion classifier with Grad-CAM explanations | PyTorch, Grad-CAM, React, Flask | 88.51% accuracy · 83.33% melanoma recall |
| **[KaaryaAI](https://github.com/ardhigagan/KaaryaAI.git)** | Multi-agent AI chief of staff across Gmail, Calendar, Drive | Python, Google APIs, Cloud Run | Vibe2Ship Hackathon 2026 |

Expand any project below for the full breakdown.

<details>
<summary><b>TRAVELMAiT — AI Travel Platform for Odisha</b></summary>

<br/>

> An intelligent full-stack travel platform built for Smart India Hackathon 2025, focused on Odisha's tourism landscape. Combines a semantic RAG pipeline with real-time third-party APIs to deliver personalised, context-aware travel recommendations.

| Attribute | Detail |
|---|---|
| **Stack** | React + Vite · Flask · MongoDB Atlas · ChromaDB · Groq / LLaMA-3.3-70B · sentence-transformers · Foursquare API · Cloudinary |
| **Scale** | Top 50 teams nationally — Smart India Hackathon 2025 |
| **Architecture** | Full RAG pipeline with semantic chunking and vector retrieval; JWT auth; mood-based trip planner |
| **Integrations** | Foursquare (hotels/restaurants), Cloudinary (photo CDN), Groq inference |
| **Deployment** | Vercel (frontend) · Render (backend) |
| **Repository** | [github.com/ardhigagan/travelmaIt](https://github.com/anshhh1101/TravelMAiT-V2.git) |

TRAVELMAiT is more than a travel guide — it is a domain-specific AI agent that understands Odisha's cultural and geographic nuances. The RAG pipeline retrieves semantically relevant destination data and passes it to an LLaMA-3.3-70B model for grounded, hallucination-resistant responses. Built with collaborator Anshuman Dev for SIH 2025, achieving national Top 50 recognition.

</details>

<details>
<summary><b>LegalLens v2.0 — NLP Contract Analysis Engine</b></summary>

<br/>

> An enterprise-grade legal AI system that automates contract review using transformer-based NLP. Reduces review time significantly while surfacing high-risk clauses with interpretable, structured output.

| Attribute | Detail |
|---|---|
| **Stack** | Python · LangChain · FAISS · Legal-BERT · LoRA · GPT-4o · BART · Streamlit |
| **Performance** | ~60% reduction in contract review time |
| **ML Techniques** | Long-doc chunking + BART summarization · Legal-BERT + LoRA fine-tuning · Zero-shot clause classification |
| **Output** | Risk heatmap dashboard · Clause-level risk scoring · Structured contract summaries |
| **Security** | On-premise vector store (FAISS); no raw document exposure |
| **Repository** | [github.com/ardhigagan/legallens](https://github.com/ardhigagan/LegalLens_v2.0.git) |

LegalLens v2.0 pipelines lengthy contracts through a chunking-and-retrieval system before running domain-adapted Legal-BERT for clause classification. LoRA fine-tuning allowed efficient adaptation with minimal compute. The result is a Streamlit dashboard that gives legal reviewers an instant, auditable risk overview — replacing hours of manual review with seconds of AI-assisted analysis.

</details>

<details>
<summary><b>Optic Disc Detection & Segmentation Pipeline</b></summary>

<br/>

> A medical imaging research pipeline that benchmarks deep learning against classical unsupervised methods for optic disc segmentation in retinal fundus images. Research paper co-authored and in progress.

| Attribute | Detail |
|---|---|
| **Stack** | Python · OpenCV · U-Net CNN · Scikit-learn · K-Means · DBSCAN |
| **Performance** | 92.17% Mean Dice Coefficient · 99.76% Pixel Accuracy (U-Net) |
| **Techniques** | Supervised CNN (U-Net) vs. unsupervised clustering (K-Means, DBSCAN) |
| **Preprocessing** | ROI-CLAHE · Mathematical elliptical fitting for zero-training boundary detection |
| **Impact** | Co-authored research paper (in progress); contributes to accessible retinal diagnostics |
| **Repository** | [github.com/ardhigagan/optic-disc-seg](https://github.com/ardhigagan/Optic-Disc-Detection.git) |

This pipeline establishes a rigorous comparative study between a trained U-Net architecture and unsupervised clustering baselines. The unsupervised path uses targeted preprocessing — ROI-CLAHE contrast enhancement and elliptical fitting — to achieve competitive boundary localisation without any labelled training data, making it viable for low-resource clinical settings.

</details>

<details>
<summary><b>AI-Based Skin Lesion Classification with Explainability</b></summary>

<br/>

> A deep learning system that classifies dermoscopic images into seven skin lesion types and explains each prediction with Grad-CAM heatmaps. Built as a first-opinion screening aid with melanoma recall as the priority metric.

| Attribute | Detail |
|---|---|
| **Stack** | Python · PyTorch · torchvision · OpenCV · NumPy · pandas · scikit-learn · Matplotlib · pytorch-grad-cam · React · Flask |
| **Dataset** | HAM10000 · 7 classes (AK, BCC, BKL, DF, MEL, NV, VASC) · 70:30 train/test split |
| **Models** | ResNet50, EfficientNet-B0, DenseNet121 (ImageNet transfer learning) compared across 20 configurations with block-based fine-tuning |
| **Preprocessing** | Hair removal · white-streak removal · CLAHE contrast enhancement · offline augmentation of minority classes |
| **Performance** | Selected model (DenseNet121, last 2 blocks): **88.51% accuracy · 83.33% melanoma recall**, exceeding the targets of 85% accuracy and 80% melanoma recall |
| **Explainability** | Grad-CAM heatmaps and overlays returned with every prediction |
| **Application** | React frontend and Flask backend serving predicted class, per-class confidence scores, Grad-CAM output and medical disclaimers |
| **Team** | Team project with Kanak Bahara, Anshuman Dev, Ashutosh Kumar, Sukriti Raj and Debopriyo Lahiri; guided by Abhijit Deuri, School of Computer Engineering, KIIT |
| **Repository** | [github.com/ardhigagan/AI-BASED-SKIN-LESION-CLASSIFICATION-WITH-EXPLAINABILITY](https://github.com/ardhigagan/AI-BASED-SKIN-LESION-CLASSIFICATION-WITH-EXPLAINABILITY.git) |

The pipeline runs preprocessing, resizing to 224×224 with ImageNet normalisation, CNN classification, and then a Grad-CAM explanation. Fine-tuning gave the largest gain, lifting accuracy from 62-68% for frozen backbones to 79-89%. Other configurations traded accuracy for recall, for example EfficientNet-B0 reached 84.52% melanoma recall and ResNet50 reached 87.80%.

*Evaluation note: checkpoints were selected on the test split, so reported scores should be confirmed on independent data. This tool is for educational and research purposes only and is not a medical device.*

</details>

<details>
<summary><b>KaaryaAI — AI Chief of Staff (Multi-Agent Productivity App)</b></summary>

<br/>

> A multi-agent AI productivity system built for the Vibe2Ship Hackathon 2026 (Coding Ninjas × Google for Developers). Integrates Gmail, Google Calendar, and Google Drive into a single intelligent workflow orchestrator.

| Attribute | Detail |
|---|---|
| **Stack** | Python · Multi-Agent Pipeline · Gmail API · Google Calendar API · Google Drive API · Google Cloud Run |
| **Architecture** | Multi-agent orchestration with domain-specific sub-agents per integration |
| **Deployment** | Google Cloud Run (serverless, production-deployed) |
| **Hackathon** | Vibe2Ship 2026 — Coding Ninjas × Google for Developers |
| **Capability** | Email triage · Meeting scheduling · Document retrieval · Cross-service task delegation |
| **Repository** | [github.com/ardhigagan/kaaryaai](https://github.com/ardhigagan/KaaryaAI.git) |

KaaryaAI demonstrates end-to-end agentic design — a central orchestrator decomposes user intent and delegates to specialised sub-agents handling Gmail, Calendar, and Drive independently. Deployed on Google Cloud Run for zero-downtime serverless execution. Submitted as a complete production-ready build within the hackathon window.

</details>

---

## Tech Stack

| Area | Tools |
|---|---|
| **Languages** | Python · Java · JavaScript · C |
| **Frontend** | React · Vite · HTML · CSS · Tailwind |
| **Backend & Data** | Flask · MongoDB · Redis · MySQL · REST APIs · JWT auth |
| **AI / ML** | PyTorch · TensorFlow · scikit-learn · OpenCV · LightGBM · HuggingFace · LangChain · FAISS · ChromaDB · Groq · LLaMA-3.3 · sentence-transformers · Legal-BERT · LoRA · BART · Grad-CAM |
| **Cloud & Tooling** | Google Cloud Run · Docker · Vercel · Render · Git · GitHub |
| **Analytics** | Pandas · NumPy · Matplotlib · Seaborn · Tableau · Power BI · Streamlit |
| **CS Fundamentals** | DSA · OOP · DBMS · Operating Systems · Computer Networks · System Design |

<p>
  <img src="https://skillicons.dev/icons?i=python,java,js,c,react,vite,tailwind,flask,mongodb,redis,mysql,pytorch,tensorflow,sklearn,opencv,gcp,docker,git,github&perline=10"/>
</p>

---

## Achievements

| Recognition | Details |
|---|---|
| **Smart India Hackathon 2025** | Top 50 nationally, TRAVELMAiT AI Travel Platform |
| **AINCAT 2026** | AIR 1861 · Top 7% nationally · 93.53 percentile |
| **Codequezt #30 (Naukri Campus)** | Rank 43 of 10,591 · Top 0.4% nationally |
| **LeetCode** | 530+ problems solved · Contest rating 1745 (Top 11.05%) · 365-Day Badge |
| **Vibe2Ship Hackathon 2026** | Submitted KaaryaAI, a multi-agent AI app on Google Cloud Run |
| **Google × Kaggle AI Agents Course** | Completed the 5-Day AI Agents Intensive |
| **Gridlock Hackathon 2.0** | Traffic demand prediction with LightGBM · Leaderboard score ~86% |

## Certifications

IBM Machine Learning Specialization · IBM Data Science Professional Certificate · Google Data Analytics Professional Certificate · Google × Kaggle AI Agents Intensive 2026 · Cisco Networking Academy (CCNA coursework) · ExcelR Power BI Data Visualization · GeeksforGeeks 160 Days of Problem Solving

---

## Currently

| | |
|---|---|
| **Learning** | Agentic AI architectures and multi-agent orchestration · System design for distributed ML inference · Deep reinforcement learning |
| **Building** | TRAVELMAiT v2 (enhanced RAG pipeline, mobile-first redesign) · Open-source LLM tooling for domain-specific RAG · Data engineering pipelines |
| **Exploring** | LLM fine-tuning on constrained compute (QLoRA, PEFT) · Knowledge graph integration with vector retrieval · MLOps for production AI |

---

## Contact

Open to AI/ML engineering internships, software engineering roles, data science positions and research collaborations in NLP or computer vision.

**Email:** [agagan2005@gmail.com](mailto:agagan2005@gmail.com) · **LinkedIn:** [ardhigagan](https://linkedin.com/in/ardhigagan) · **Portfolio:** [ardhigagan.netlify.app](https://ardhigagan.netlify.app/)
