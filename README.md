# Compute-Kondratiev-Replication
Raw Compute, Effective Compute, and Financial Instability in the AI Era
# Replication Package: The Dawn of the Sixth Kondratiev Wave?  
Raw Compute, Effective Compute, and Financial Instability in the AI Era

**Author:** Amane Rihin (Independent Researcher)  
**Paper Version:** v1 (Submission-ready, June 2026)  
**SSRN Working Paper** (link will be added after SSRN upload)

This repository provides the complete replication materials for the paper *“The Dawn of the Sixth Kondratiev Wave? Raw Compute, Effective Compute, and Financial Instability in the AI Era”*.

### Core Mechanism
The paper studies the asymmetric substitution between **raw compute** (Cʳᵃʷ) and **effective compute** (Cᵉᶠᶠ = µ · Cʳᵃʷ), the resulting US–China technological bifurcation, and the Minsky-Perez financial instability risk created by absorption lags.

### Repository Contents
- `data/` – Source-tagged CSV panels (GPU rental, capex, Entity List, synthetic-control donor pool)
- `workbooks/` – PIM_schema.xlsx, NLP vocabulary (VI/VD), quality-weight tables
- `code/` – 
  - PIM (perpetual-inventory method) implementation
  - Semantic absorption-mismatch index (embedding-based)
  - One-step GMM calibration of compute-market Lerner index
  - Hyperscaler capex-deepening regressions
  - Stacked event-study / modern staggered-DID scripts
  - Synthetic-control module for SMIC (Entity List shock)
  - Minsky-Perez bifurcation & inverted-U sanction-efficiency simulations
- `notebooks/` – All figure reproduction (Figure 1–5)
- `output/` – Pre-generated tables and figures
- `README.md` – Full reproduction instructions (zero-config)

All synthetic, calibration, and imputed observations are **explicitly flagged**. Source-grounded rows (e.g., SMIC synthetic-control) are stored separately from calibration rows.

### How to Cite
Amane Institute for AI Economics (2026). “The Dawn of the Sixth Kondratiev Wave? Raw Compute, Effective Compute, and Financial Instability in the AI Era.” SSRN Working Paper.

**Replication DOI** (will be added after Zenodo archive)  
**Paper SSRN link** (will be added after upload)

---

**License:** MIT (code) + CC-BY 4.0 (data & documentation)  
**Last updated:** June 2026
