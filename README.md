## Yashwanth Devavarapu

Software Engineer at Barclays (Pune, India), working on internal developer platforms,
AI-driven automation agents, and large-scale modernization systems. I collaborate on
research in LLM reliability, vision-language models, medical imaging, and low-resource
language AI with teams at Stanford, Harvard Medical School / MGH, and Carnegie Mellon
University.

B.Tech in Computer Science & Engineering (Hons.) from KL University (Top 5%, CGPA 9.6/10).

### Work experience

**Barclays** · Software Engineer · Jul 2025 – Present
- Architected and developed an 8-microservice internal developer platform using Java 21, Spring Boot, PostgreSQL, and AWS, integrating vulnerability management, FinOps, database operations, and infrastructure automation into a centralized platform; scaled adoption to 100+ applications across 50+ engineering teams.
- Built LangGraph-based AI agents with MCP tool integrations to automate security scans, CVE detection, Jira ticket creation, and reporting; reduced manual triage and received the Director's Recognition Award for improving automation reliability.
- Developed AI-driven container vulnerability remediation and validation pipelines spanning 15,000+ services and 4,000+ applications, reducing remediation time from several days to under one hour.
- Designed and developed specialized AI agents for Java 8-to-21 application modernization, automating dependency analysis, code transformation, compatibility checks, testing, and validation workflows to reduce migration timelines from weeks to days.
- Designed a hybrid AWS SES–Keycloak authorization model with dynamic role provisioning and self-service onboarding for 50+ teams; developed multi-account FinOps capabilities for cost analytics, anomaly detection, forecasting, and savings recommendations, alongside GitLab migration and CI/CD onboarding for 100+ repositories.

**Barclays** · Software Engineering Intern · Jun 2024 – Jul 2024
- Developed a full-stack cache monitoring platform using Spring Boot, Thymeleaf, and Apache Ignite to track SDS and ESM cache metrics across distributed systems, providing centralized visibility into cache activity and performance.
- Implemented anomaly detection to identify unusual cache fluctuations and monitor performance variations across distributed environments, enabling faster identification of potential cache-related issues.
- Built automated email alerts for cache fluctuations and optimized data retrieval workflows, improving retrieval speed by 30%.

### Research collaborations

| | |
|---|---|
| **Stanford University, MS&E** | With Prof. Ross Shachter, investigated LLM reliability in decision analysis; developed a code-generation evaluation pipeline achieving exact solutions on 128/128 decision problems and improving gpt-4o error-feedback performance from 10.2 to 23.0 out of 29 tests. |
| **Harvard Medical School / MGH** | Co-led Dr. Xiangrui (Taylor) Zeng's research on unpaired 3D brain MRI generation; developed a wavelet diffusion model reducing reconstruction MSE from 0.088 to 0.0022, with segmentation conditioning achieving over 0.92 SSIM. |
| **Carnegie Mellon University, Prof. Min Xu's Lab** | First-authored MIRA, a mirror-image reasoning benchmark for VLMs (CVPR 2026 MMRAgI Workshop); contributed Cross-Adapter Attention Conditioning (CLAC) to Multi-LoRA Composition, improving identity consistency from 0.839 to 0.915 (submitted ICLR 2027). |
| **CMU-Africa, with Pierre Ntakirutimana** | Co-developed TabuLM and KinyaEmbed for Kinyarwanda; contributed to pretraining and evaluation, achieving 62.0% exact match on TabQA-kin and a 0.7298 Spearman correlation on SemRel2024-rw. |
| **KL University** | First-authored a Credit Card Fraud Detection paper (IEEE CONIT 2024) with Dr. K. Ashesh using Isolation Forest, Local Outlier Factor, and One-Class SVM; led a multimodal emotion-detection system achieving 92% validation accuracy. |

### Publications

**[MVEB: Massive Video Embedding Benchmark](https://arxiv.org/abs/2606.14958)** · EMNLP 2026

**Through the Looking Glass: Benchmarking Mirror Image Reasoning in Vision-Language
Models (MIRA)** · CVPR 2026 Workshop on Multimodal Reasoning and Agentic Intelligence
(MMRAgI)
First-authored benchmark evaluating mirror-image reasoning in 11 vision-language models.

**[TabuLM: Morphology-Aware Tabular Pre-training for Low-Resource
Languages](https://arxiv.org/abs/2608.26923)** · arXiv:2608.26923

**[KinyaEmbed: Contrastive Sentence Embeddings for Kinyarwanda via Multi-Stage
Curriculum Training](https://arxiv.org/abs/2608.26941)** · arXiv:2608.26941

**[Credit Card Fraud Detection Using Outlier Analysis and
Detection](https://ieeexplore.ieee.org/abstract/document/10626480/)** · IEEE CONIT 2024
First author, with Dr. K. Ashesh.

**EdgeMedBench: Benchmarking Small Language Models for Medical Question Answering** ·
IC4AI 2026

**ML-Based SDN DDoS Detection: Machine Learning-Enabled Intrusion Detection System** ·
CIMA 2026

**Physics-Informed Neural Network Analysis of Rotational Effects on Oscillatory MHD
Flow** · EPJP Journal

**Reproducible, Cross-Platform Study of Order-Book Data Structures in a Low-Latency
Matching Engine** · arXiv Preprint, 2026

**Resolving Spatial and Semantic Conflicts in Multi-LoRA Composition via Softmax Routing
and Cross-Adapter Attention Conditioning (SR-LoRA)** · Submitted, ICLR 2027

**Book Chapters** -- *Computational Intelligence in Cyber Security: Models and
Applications (Forthcoming)*
- Behavioral Analytics for Cyber Threat Detection: Machine Learning-Based Approaches
- Adaptive Security Systems: Multimodal Intelligence for Self-Learning Cyber Defense

**Technical Reviewer**
- IEM-HEALS 2026 -- International Conference on Advancing Science & Technologies in Health Science
- ICOICACS 2027 -- International Conference on Intelligent Computing and Advanced Communication Systems
- CARES 2027 -- International Conference on Computing and Artificial Intelligence for E-health Systems
- ESTSD 2027 -- International Conference on Emerging Smart Technology for Sustainable Development

### Selected projects

| | |
|---|---|
| **[Bitsmith](https://github.com/yashwanthdevavarapu/bitsmith)** | Open-source LLM quantization and GPU kernel engineering; fused INT4 dequantization-matmul Triton kernel achieving up to 1.33x speedup over FP16 cuBLAS. |
| **[PageLLM](https://github.com/yashwanthdevavarapu/pagellm)** | LLM inference engine built from scratch with a block-allocated Paged KV cache; reduced KV-cache waste from 61.7% to 7.1% and achieved 1.21x higher throughput. |
| **[KafkaBench](https://github.com/yashwanthdevavarapu/KafkaBench)** | Java 17 benchmarking and regression-testing framework for Apache Kafka, with automated fault-injection scenarios verifying zero message loss across 311K acknowledged writes. |
| **[ApexChat](https://github.com/yashwanthdevavarapu/ApexChat)** | Real-time chat application using WebSocket-based bidirectional communication and STOMP messaging, reducing communication latency by 50%. |

### Awards & honors

- KL Scholar (2021–2025) -- recognized for academic excellence at KL University
- Smart India Hackathon 2022 -- National Finalist and Runner-up
- Google DeepMind APAC Research Symposium 2026 -- Selected Student Delegate
- Meta Open Source AI Hackathon -- Finalist
- RPA Tech Club, KL University (2023–2024) -- Club Lead

### Links

- Google Scholar: https://scholar.google.com/citations?user=mszLYGcAAAAJ&hl=en
- LinkedIn: https://www.linkedin.com/in/yashwanthdevavarapu/
- GitHub: https://github.com/yashwanthdevavarapu

📫 yashwanthdevavarapu@gmail.com
