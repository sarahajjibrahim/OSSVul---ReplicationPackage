# OSS Vulnerability Dataset and Model Evaluation Framework

This project is archived on Zenodo and is currently **under peer review**.
🔗 Zenodo record: https://zenodo.org/records/17970073  

---

## Overview

This archive contains datasets and experimental code used in a study on **open-source software vulnerability detection**.  
It integrates vulnerability information from the **National Vulnerability Database (NVD)** with software development artifacts extracted from GitHub, providing a unified framework for dataset construction and model evaluation.

Vulnerability detection is performed at the **sample level**, with results aggregated at the **CVE level** to reflect practical vulnerability identification scenarios.

---

## Contents

- **CVE Data Collection**
- **Model Data Collection**
- **Model Experiments**
- **CVE_data.xlsx**

---

## CVE Data Collection

This component includes scripts used to construct a unified CVE dataset.  
CVE records from **1999 to July 2024** were collected from the NVD and consolidated into the file `CVE_data.xlsx`.

References to GitHub artifacts (commits, pull requests, and issues) were extracted from CVE entries and filtered to retain valid artifacts. Artifact creation timestamps and temporal metrics were computed to support time-aware analysis.

---

## Model Data Collection

This component provides scripts for constructing **model-specific inputs**.  
Datasets were generated at the **artifact level** and include both **vulnerable** and **non-vulnerable** samples.

Due to dataset size, intermediate CSV outputs were merged during preprocessing. Temporal ordering was preserved by splitting data into **RQ2** and **RQ3** subsets, which are provided as experimental datasets.

---

## Model Experiments

This component contains experimental code, configurations, and datasets used to evaluate the following vulnerability detection models:

- MemVul  
- VulCurator  
- PatchRNN  
- LineVul  
- DeepTraVul  

All experiments are conducted independently using a **consistent evaluation protocol**.  
Models operate at the sample level, and a **CVE is considered vulnerable if at least one associated sample is predicted as vulnerable**.

---

## Notes

- All datasets and experimental scripts required to reproduce the reported results are included in the Zenodo archive.
- The consolidated CVE dataset is provided in `CVE_data.xlsx`.
- This archive is intended to support **reproducible research** in software vulnerability detection.
- Licensing and citation information will be released upon acceptance.
