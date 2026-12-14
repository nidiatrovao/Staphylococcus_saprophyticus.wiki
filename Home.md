# Comparative Genomics and Resistome Architecture of *Staphylococcus saprophyticus*

Welcome to the documentation Wiki for our comparative genomics, mobilome, and phylodynamic study of *Staphylococcus saprophyticus* across spaceflight (**International Space Station, ISS**; $n = 83$) and terrestrial ($n = 501$) cohorts ($N = 584$ quality-filtered assemblies).

---

## Workflow Modules

| Step | Wiki Page | Script / Directory in Repository | Primary Tools |
| :--- | :--- | :--- | :--- |
| **1** | [Cohort Assembly & Quality Control](1.-Cohort-Assembly-and-Quality-Control) | `Code/comparative_analysis/qc.sh` | NCBI Datasets, QUAST `v5.2.0`, CheckM2 `v1.0.1` |
| **2** | [AMR & Replicon Localization](2.-AMR-and-Replicon-Localization) | `Code/comparative_analysis/amr_and_mobsuite.sh` | AMRFinderPlus `v3.12.8`, MOB-suite `v3.1.9` |
| **3** | [mecA Flanking Mobilome Extraction](3.-mecA-Flanking-Mobilome-Extraction) | `Code/comparative_analysis/mobilome.py` | Prokka `v1.14.6`, BLASTn `v2.15.0` (`ISfinder`) |
| **4** | [SCCmec Architecture & ccr Typing](4.-SCCmec-Architecture-and-ccr-Typing) | `Code/comparative_analysis/mobilome_visualization.R` | R `4.3.2` (`ggplot2`, `ggdist`), MAFFT |
| **5** | [Comparative Plasmid Analysis](5.-Comparative-Plasmid-Analysis) | `Code/comparative_analysis/comparative_plasmid_analysis.sh` | Bakta `v1.12.2`, BLASTN `v2.17.0+`, Biopython |
| **6** | [Time-Calibrated Phylodynamics](6.-Time-Calibrated-Phylodynamics) | `Code/phylodynamics/README_TreeTime.md` | IQ-TREE, TreeTime |

---

## Environment Setup

All comparative genomics dependencies are specified in [`Code/comparative_analysis/environment.yml`](https://github.com/nidiatrovao/Staphylococcus_saprophyticus/blob/main/Code/comparative_analysis/environment.yml):

```bash
mamba env create -f Code/comparative_analysis/environment.yml
conda activate ssap_resistome
```

---

## Data Availability

* **Hybrid Assembly (`F11_3S_D3_EB2`):** NCBI GenBank accession `GCA_053621635.1`
* **Global Cohort ($N = 584$):** Assembly (`GCA_`), BioSample (`SAMN`/`SAMEA`), BioProject (`PRJNA`/`PRJEB`), and SRA (`SRR`/`ERR`) accessions are provided in Supplementary Table 2 of the manuscript.
