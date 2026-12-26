# Hi, I'm Pavan Pancholi

I'm an undergraduate in Bioinformatics & Computational Biology at UMBC, graduating in 2028. My projects are
about software for health and biology data: web platforms, fast data tools and machine learning.

**I'm looking for a summer 2027 internship in software engineering, machine learning or AI.**

[LinkedIn](https://www.linkedin.com/in/pavan-pancholi-9a352b2b3/) · [pavanp2@umbc.edu](mailto:pavanp2@umbc.edu)

## Featured projects

### [ClinicalTrials Intelligence Platform](https://github.com/PavanPancholi/clinicaltrials-platform)

A full-stack web app to search, compare and analyze real trials from ClinicalTrials.gov. It has user roles,
background imports, PDF reports, and optional plain-English questions answered with quoted sources.

- **Result:** a two-word database search takes 2 ms with a full-text index and 1,007 ms with a plain scan
  (median, 100,000 synthetic trials)
- **Built with:** Python, FastAPI, PostgreSQL, Redis, Celery, React, TypeScript, Docker

### [fast-data-engine](https://github.com/PavanPancholi/fast-data-engine)

A command-line tool that filters, sorts, groups and summarizes large CSV files on all CPU cores, with no runtime
dependencies beyond the C++ standard library.

- **Result:** 6 to 14 times faster than pandas on three typical jobs (5 million rows, 4 cores)
- **Built with:** C++20, CMake, GoogleTest, Google Benchmark

### [BioInsight](https://github.com/PavanPancholi/bioinsight)

Gene expression analysis from raw numbers to tested conclusions, with a dashboard, a REST API and a trained model
that tells two lung cancer subtypes apart. For research and education only.

- **Result:** ROC-AUC of 0.986 on 175 tumors from a Swedish hospital, after training on 1,017 American tumors
- **Built with:** Python, scikit-learn, PyTorch, FastAPI, PostgreSQL, Streamlit

| ClinicalTrials platform: comparing three trials | BioInsight: model results |
|---|---|
| [![Three clinical trials side by side with their timelines](https://raw.githubusercontent.com/PavanPancholi/clinicaltrials-platform/main/docs/images/compare.png)](https://github.com/PavanPancholi/clinicaltrials-platform) | [![Charts of the lung cancer model's test results](https://raw.githubusercontent.com/PavanPancholi/bioinsight/main/docs/images/results.png)](https://github.com/PavanPancholi/bioinsight) |

## Earlier projects

- [Gene-Expression-Pipeline](https://github.com/PavanPancholi/Gene-Expression-Pipeline): how a high-fat diet changes
  gene expression in mouse brown fat, in Python. BioInsight grew out of it.
- [Clinical-Trials-Analytics-Dashboard](https://github.com/PavanPancholi/Clinical-Trials-Analytics-Dashboard): a
  Streamlit dashboard that cleans and charts patient and adverse event data, using synthetic patients.

## Tools in these projects

- **Languages:** Python, C++, TypeScript, SQL
- **Machine learning and data:** scikit-learn, PyTorch, pandas, NumPy, SciPy, Plotly
- **Web and databases:** FastAPI, React, PostgreSQL, Redis, Celery
- **Testing and delivery:** Pytest, GoogleTest, Docker, GitHub Actions
