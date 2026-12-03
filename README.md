<div align="center">

<img src="assets/debjit-hero.svg" alt="Debjit Dey — Computer Science postgraduate: AI/ML, Biomedical NLP and full-stack development" width="100%" />

<br/>

**AI/ML · Python · Deep Learning · Biomedical NLP · Knowledge Graphs · GNNs**

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://deydebjit8.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-Deydebjit8-1D4ED8?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Deydebjit8)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-2563EB?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/debjit-dey-99987b278)
[![Email](https://img.shields.io/badge/Email-debjitdey631%40gmail.com-3B82F6?style=for-the-badge&logo=gmail&logoColor=EAF2FF)](mailto:debjitdey631@gmail.com)

</div>

---

## About

I am a Computer Science postgraduate from the **University of Calcutta**. My academic and project work covers **machine learning, deep learning, biomedical NLP, knowledge graphs, graph neural networks and full-stack web development**.

My final-year M.Sc. project, **CHARTA**, is an explainable clinical AI pipeline for hospital readmission-risk prediction. I like taking a problem from first principles through implementation and evaluation, and I try to keep the design explainable and the claims honest.

## Current focus and career interests

- **Education:** M.Sc. Computer Science, University of Calcutta (2024–2026)
- **Focus areas:** AI/ML, Deep Learning, Computer Vision, Biomedical NLP, Knowledge Graphs and GNNs
- **Development interests:** Python, backend systems, databases, REST APIs and cloud technologies
- **Research interest:** explainable AI for clinical text and readmission-risk modelling
- **Open to:** Software Developer, Software Engineer, AI/ML Engineer, Cloud, Data Science, and Technology Consulting/Analyst roles
- **Based in** Bhatpara, West Bengal, India · **Languages:** Bengali (native), English, Hindi

**Interests:** explainable and trustworthy AI · biomedical language models and clinical NLP · knowledge-graph construction and graph representation learning · applied machine learning and model evaluation · reliable APIs, containerisation and deployment.

## Technical expertise

<table>
  <tr>
    <td><strong>Programming</strong></td>
    <td>Python · C · C++ · Java · SQL · JavaScript</td>
  </tr>
  <tr>
    <td><strong>AI/ML &amp; Data Science</strong></td>
    <td>Machine Learning · Deep Learning · Scikit-learn · NumPy · Pandas · Matplotlib · TensorFlow · PyTorch · OpenCV · Computer Vision · CNN · LSTM</td>
  </tr>
  <tr>
    <td><strong>NLP &amp; Graph Technologies</strong></td>
    <td>Biomedical NLP · ClinicalBERT · scispaCy · Named Entity Recognition · Entity Linking · Relation Extraction · Knowledge Graphs · Graph Neural Networks · PyTorch Geometric</td>
  </tr>
  <tr>
    <td><strong>Web &amp; Backend</strong></td>
    <td>HTML · CSS · JavaScript · Django · FastAPI · React · TypeScript · Tailwind CSS</td>
  </tr>
  <tr>
    <td><strong>Databases &amp; APIs</strong></td>
    <td>MySQL · MongoDB · REST APIs</td>
  </tr>
  <tr>
    <td><strong>DevOps (project use)</strong></td>
    <td>Docker · Git · GitHub · GitHub Actions (CI)</td>
  </tr>
  <tr>
    <td><strong>Cloud (conceptual knowledge)</strong></td>
    <td>Cloud Computing · Amazon Web Services (AWS) · Microsoft Azure</td>
  </tr>
  <tr>
    <td><strong>CS Fundamentals</strong></td>
    <td>Data Structures &amp; Algorithms · OOP · DBMS · Operating Systems · Computer Networks · Software Development</td>
  </tr>
  <tr>
    <td><strong>Tools &amp; OS</strong></td>
    <td>Jupyter Notebook · VS Code · Windows · Ubuntu · Fedora · Kali Linux</td>
  </tr>
</table>

## Featured projects

### 1. CHARTA — Clinical Healthcare AI Readmission Tracking and Assessment Framework

*M.Sc. final-year major project · Feb 2026 – Jun 2026 · with Shirshendu Sen · supervised by Sri Prabin Subba*

**An explainable clinical AI framework for 30-day hospital readmission-risk prediction from unstructured clinical notes**, built on biomedical NLP, ClinicalBERT, knowledge graphs and graph neural networks.

**Pipeline at a glance**

`Clinical Notes` → `Biomedical NLP` → `Entity Linking & Relations` → `Patient Knowledge Graph` → `GNN Risk Prediction & Explanation`

- Clinical text preprocessing (encoding repair, abbreviation expansion, sentence segmentation).
- Biomedical named entity recognition with scispaCy, with MeSH and RxNorm entity linking.
- Clinical relation extraction with ClinicalBERT.
- Heterogeneous patient knowledge graphs built with PyTorch Geometric.
- GraphSAGE-based readmission-risk prediction (ClinicalGraphSAGE).
- Entity-importance-based explanations with a plain-English summary.
- FastAPI backend and React frontend, containerised with Docker.

**Reported evaluation results** (project report; each metric uses a different evaluation setup)

| Component | Result | Evaluation setup |
|---|---:|---|
| Named Entity Recognition | F1: 0.777 | NCBI Disease |
| Relation Extraction | F1: 0.671 | BC5CDR |
| Entity Linking | Acc@1: 0.720 | Manual check, n = 40 |
| Readmission prediction | Test AUROC: 0.8037 | MTSamples, heuristic proxy labels |
| Explanation coverage | 94.1% | Reports with at least 3 named clinical entities |

**Technology:** Python · scispaCy · MeSH · RxNorm · ClinicalBERT · PyTorch · PyTorch Geometric · FastAPI · React · TypeScript · Tailwind CSS · MySQL · Docker

[**View CHARTA repository →**](https://github.com/Deydebjit8/MSc-NLP-Project)

> **Research limitation:** CHARTA uses open-access data (MTSamples and OpenI IU-XRay, as documented in the report). MTSamples has no verified readmission outcomes, so the readmission labels are heuristic proxies generated from document metadata. CHARTA is an academic research prototype, not a clinically validated medical prediction system. The repository can run with an untrained placeholder checkpoint for pipeline testing only; that placeholder is not a trained predictive model.

### 2. Information Security Using Artificial Neural Network (Survey and Implementation)

*B.Sc. (Hons.) final-year group project · Jan 2024 – Apr 2024 · with Arka Maity and Shouvik Sarkar · supervised by Dr. Soumya Paul*

A survey of ANN-based information-security techniques, with a Python implementation of a symmetric-key encryption/decryption heuristic organised as an eight-node feed-forward data flow.

- Key generation.
- XOR and index-preserving rearrangement.
- Eight-node processing workflow for encryption and decryption.
- FastAPI backend with MySQL integration.
- React, TypeScript and Tailwind client, plus a CLI.
- pytest suite, Docker and GitHub Actions CI.

**Technology:** Python · ANN concepts · Symmetric-key cryptography · FastAPI · SQLAlchemy · MySQL · React · TypeScript · Tailwind CSS · pytest · Docker · GitHub Actions

[**View ANN security project →**](https://github.com/Deydebjit8/Bsc_Ann_Cryptography_Project)

> **Security limitation:** This is an educational prototype, not production cryptography. It has no learning step and no authentication, and its message-derived repeating-XOR approach provides no modern cryptographic security or integrity protection. Do not use it to protect real or sensitive data.

## Academic work and research

These are academic work, kept separate from the implemented projects above.

### Image Caption Generation Using CNN–LSTM Architecture
*Individual M.Sc. seminar and presentation · Semester III · Paper CSMP306 · Asutosh College, University of Calcutta · supervised by Sri Prabin Subba*

A written seminar report and slide presentation on the CNN–LSTM encoder–decoder approach to image captioning: CNN-based image feature extraction, LSTM-based sequential caption generation, word embeddings, tokenization, softmax, teacher forcing, cross-entropy loss and beam search, the Flickr8k, Flickr30k and MS COCO datasets, and BLEU, METEOR and CIDEr evaluation.

*Scope: a literature and concepts seminar. It is not a deployed product, a trained implementation or a benchmark result.*

### Microsoft Cloud Computing Journey — academic group presentation
*Academic group presentation · B.Sc. (Hons.) Computer Science, Ramakrishna Mission Vivekananda Centenary College*

An academic exploration of cloud computing fundamentals and Microsoft's cloud portfolio: Azure, IaaS, PaaS and SaaS, Microsoft 365 and Dynamics 365, Azure data and AI services (Data Lake Storage, Databricks, Synapse Analytics, Azure AI), operations and resilience services (Azure Monitor, Logic Apps, Site Recovery), hybrid and multi-cloud concepts with Azure Arc, and scalability, security and governance.

*Scope: academic study of cloud concepts. It is not hands-on cloud deployment or architecture experience.*

## Internship experience

### Web Development Intern — Smart Nuts and Bolts (SNB)
*Remote · Tirupati, Andhra Pradesh | June 2023 – July 2023*

- Developed an online learning platform using HTML, CSS, JavaScript, Django and SQL-based data management.
- Implemented user authentication and integrated payment-gateway functionality for secure transactions.
- Designed data storage and retrieval workflows using SQL databases.

### Intern — Bangla Isolated Character Dataset
*West Bengal State University, Kolkata | September 2022 – February 2023*

- Prepared data collection forms and datasets of Bangla isolated characters.
- Collaborated with team members during data collection and research activities.

## Education

| Qualification | Institution | Period | Result |
|---|---|---:|---:|
| M.Sc. Computer Science | University of Calcutta | 2024–2026 | CGPA: 6.453 |
| B.Sc. (Hons.) Computer Science | Ramakrishna Mission Vivekananda Centenary College | 2021–2024 | CGPA: 7.97 |
| Higher Secondary | Bhatpara Amarkrishna Pathsala | 2021 | 74.50% |
| Secondary | Bhatpara Amarkrishna Pathsala | 2019 | 70.30% |

## Certifications and professional learning

- **IBM SkillsBuild** — From Learner to Builder: Become an AI Agent Architect (2025)
- **Course on Computer Concepts (CCC)**, Vedanta Foundation via RK Mission Training Centre — Grade A+ (2024)
- **Spoken Tutorial Project, IIT Bombay** — Python 3.4.3, score 80% (2023)
- **Red Hat Global Tech Summit** (participation) — Career Advancement through Red Hat Technologies and DevOps (2022)
- **Anudip Foundation** — Certificate in Accounting and Excel Expert, Grade B1 (2021)

## Workshops and academic activities

- **Workshop on Quantum Computing in Biology** — Ramakrishna Mission Vidyamandira (participation, 2026)

## GitHub activity

<div align="center">

<a href="https://github.com/Deydebjit8?tab=repositories">
  <img height="170" alt="Most used programming languages in public repositories" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Deydebjit8&layout=compact&hide_border=true&bg_color=0B1224&title_color=3B82F6&text_color=EAF2FF" />
</a>

</div>

The live contribution calendar and repository activity are available directly on my [GitHub profile](https://github.com/Deydebjit8).
## Developer Network

<div align="center">

**Friends & fellow developers**

<a href="https://github.com/subhrapratim07"><img src="https://img.shields.io/badge/subhrapratim07-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="subhrapratim07 GitHub profile" /></a>
<a href="https://github.com/Bipasha1003"><img src="https://img.shields.io/badge/Bipasha1003-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="Bipasha1003 GitHub profile" /></a>
<a href="https://github.com/Malay-M"><img src="https://img.shields.io/badge/Malay--M-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="Malay-M GitHub profile" /></a>

<a href="https://github.com/19-12-2004"><img src="https://img.shields.io/badge/19--12--2004-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="19-12-2004 GitHub profile" /></a>
<a href="https://github.com/shirshendu-sen"><img src="https://img.shields.io/badge/shirshendu--sen-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="shirshendu-sen GitHub profile" /></a>
<a href="https://github.com/Souvik-Bhattacharya"><img src="https://img.shields.io/badge/Souvik--Bhattacharya-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="Souvik-Bhattacharya GitHub profile" /></a>

</div>

A small circle of developers sharing ideas, learning, and building through code.

## Contact and professional links

Interested in connecting with people working across **software engineering, AI/ML, NLP, graph learning, and applied research**.

- LinkedIn: [debjit-dey-99987b278](https://www.linkedin.com/in/debjit-dey-99987b278)
- GitHub: [Deydebjit8](https://github.com/Deydebjit8)
- Email: [debjitdey631@gmail.com](mailto:debjitdey631@gmail.com)

<div align="center">

[![Explore my repositories](https://img.shields.io/badge/Explore_my_repositories-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Deydebjit8?tab=repositories)
[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0B1224?style=for-the-badge&logo=linkedin&logoColor=EAF2FF)](https://www.linkedin.com/in/debjit-dey-99987b278)

</div>

<div align="center">

<img src="assets/debjit-footer.svg" alt="Biomedical NLP to Knowledge Graphs to GNN to Explainable AI" width="100%" />

<sub>LET'S BUILD SOMETHING INTELLIGENT.</sub>

</div>