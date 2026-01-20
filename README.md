# Somatic Variant Calling with GATK Mutect2 (Matched, Pooled Normal, and Tumor-Only)

This repository provides a **comprehensive, end-to-end somatic variant calling workflow** using **GATK Mutect2**, covering both **gold-standard matched tumor–normal analysis** and **real-world unmatched sample strategies**.

The pipeline is designed for **WGS data (hg38)** and follows **GATK Best Practices**, with extensive comments explaining *why* each step is performed and *when* alternative strategies are appropriate.

---

## 🔬 Analysis Strategies Implemented

### 1️⃣ Matched Tumor–Normal (Gold Standard)
- Highest specificity for somatic mutation detection
- Direct subtraction of patient-specific germline variants
- Recommended for:
  - Clinical genomics
  - Precision oncology
  - Publication-quality analyses

### 2️⃣ Pooled Normal Approach
- Combines multiple normal samples into a single reference
- Useful when matched normals are unavailable
- Reduces germline leakage and technical artifacts

### 3️⃣ Custom Panel of Normals (PoN)
- Study-specific artifact database
- Best when ≥10 normal samples are available
- Removes recurrent sequencing and alignment artifacts

### 4️⃣ Tumor-Only Analysis
- For archival or cost-constrained datasets
- Relies heavily on population databases and aggressive filtering
- Highest false-positive risk → requires strict validation

---

## 🧬 Workflow Overview

1. Reference preparation (hg38)
2. Read QC (FastQC)
3. Alignment (BWA-MEM)
4. Sorting & duplicate marking
5. Base Quality Score Recalibration (BQSR)
   - **Essential for normals**
   - **Optional for tumors (minimal impact per GATK)**
6. Alignment metrics & insert size QC
7. Somatic variant calling (Mutect2)
8. Contamination estimation
9. Read orientation artifact modeling
10. Variant filtering (FilterMutectCalls)
11. High-confidence somatic filtering
12. Functional annotation (Funcotator)
13. Conversion to tabular format for downstream analysis

---

## 🧪 Expected Results (WGS, hg38)

| Strategy | High-Confidence Variants |
|--------|--------------------------|
| Matched tumor–normal | ~500–5,000 |
| Pooled normal | ~400–4,000 |
| Custom PoN | ~800–8,000 |
| Tumor-only | ~100–1,000 |

**Quality indicators**
- Contamination < 2–5%
- Ti/Tv ratio ~2.0–3.0
- Median TLOD ≥ 6–10
- VAF distributions consistent with tumor clonality

---

## ⚠️ Important Notes

### Base Quality Score Recalibration (BQSR)
- **Normal samples:** strongly recommended
- **Tumor samples:** optional  
  - Most useful for **WGS**, **high-coverage data**, and **high-quality known sites**
  - GATK notes BQSR has *minimal impact* on tumor BAMs  
  ✔️ *Not fatal, included here for completeness*

---

## 🛠️ Software Requirements

- GATK ≥ 4.4
- samtools
- bcftools
- bwa
- fastqc
- seqtk
- Conda (recommended)

---

## 📂 Reference & Resource Files

- hg38 reference genome
- dbSNP (known sites)
- gnomAD (germline resource)
- GATK PoN (or custom PoN)
- Exome/WGS interval lists (for contamination estimation)

All required resources are documented in the pipeline script.

---

## 🧠 Best Practices & Troubleshooting

**Too few variants**
- Check filtering thresholds
- Verify tumor purity
- Review sequencing depth

**Too many variants**
- Likely artifacts or contamination
- Increase stringency
- Validate using orthogonal methods

**Inconsistent results**
- Expected across strategies
- Prioritize variants detected in multiple approaches
- Use matched analysis as reference when available

---

## 📌 Disclaimer

This pipeline is provided **for demonstration and educational purposes**. 

---

