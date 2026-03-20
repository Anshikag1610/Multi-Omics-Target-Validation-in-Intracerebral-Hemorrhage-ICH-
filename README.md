# 🧬 Multi-Omics Target Validation in Intracerebral Hemorrhage (ICH)

## 📖 Overview
This project focuses on identifying and validating potential therapeutic targets for **Intracerebral Hemorrhage (ICH)** using a multi-omics and AI-driven approach.

The study integrates:
- Genetic evidence
- Transcriptomic datasets
- Pathway analysis
- Druggability assessment

to prioritize biologically relevant targets for stroke treatment.

---

## 🎯 Objectives
- Identify disease-associated genes using Open Targets
- Rank targets using an AI-based scoring model
- Validate targets using transcriptomic datasets (GEO)
- Distinguish between **causal genes** and **druggable targets**

---

## 🧠 Key Findings
- **Top prioritized targets:** ACE, COL4A1, COL4A2
- **Validated genes:** COL4A1 and COL4A2 showed significant upregulation at hemorrhage site :contentReference[oaicite:0]{index=0}
- ACE identified as a **druggable target** linked to hypertension (major ICH risk factor)
- Structural genes (COL4A1/2) act as **disease drivers but are less druggable**

---

## 🧪 Methodology

### 1. Target Identification
- Open Targets Platform used for ICH-associated genes
- ~1200 genes analyzed

### 2. AI-Based Target Prioritization
Custom scoring model:AI_Target_Score = 0.6Genetic + 0.15Expression + 0.15Pathway + 0.10Druggability


### 3. Multi-Omics Validation
Datasets used:
- **GSE24265** → Spatial validation (brain tissue)
- **GSE125512** → Temporal validation (disease progression)

Criteria:
- p-value < 0.05
- |log2FC| > 0.3

---

## 📊 Results Summary

| Gene     | Role | Validation | Final Decision |
|----------|------|-----------|---------------|
| COL4A1   | Vessel structure | Significant | ✅ GO |
| COL4A2   | Vessel integrity | Significant | ✅ GO |
| ACE      | Hypertension     | Not significant | ❌ NO-GO |
| ADGRG1   | Vascular development | Not significant | ❌ NO-GO |
| KAT6B    | Epigenetic regulator | Not significant | ❌ NO-GO |

---

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy, SciPy, Matplotlib)
- Open Targets Platform
- NCBI GEO
- Reactome
- UniProt
- ChEMBL

---

## 📂 Repository Structure
Codes/ → Python scripts & notebooks
Figures/ → Plots and visualizations
README.md → Project description

---

## 📈 Key Insight
This study demonstrates how **AI-based biological weighting improves target prioritization** compared to traditional expression-based ranking.

---

## 🚀 Future Scope
- Integration of proteomics data
- Network-based drug target prediction
- Drug repurposing analysis

---

## 👩‍💻 Author
**Anshika Gupta**  
M.Tech Bioinformatics | IIIT Allahabad  

---

## 📎 References
- Global Burden of Disease Study (Lancet Neurology)
- Open Targets Platform
- GEO Datasets (GSE24265, GSE125512)
