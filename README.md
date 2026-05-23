# policytrace_sna

A lightweight Python prototype for extracting structured signals from policy documents.

This project analyzes policy documents through keyword extraction, n-gram analysis, actor/instrument matching, document clustering, and co-occurrence networks. The goal is not automated policy scoring, but reproducible policy signal extraction for expert interpretation, stakeholder mapping, and pre-interview preparation.
## Current status

This repository is an early-stage research software prototype.  
The initial version focuses on transparent, rule-based and statistical text analysis rather than black-box automated evaluation.
## Design principle

PolicyTrace does not measure policy capability directly.  
It extracts documentary signals that can help researchers decide where to look, whom to ask, and what to verify.

policytrace_sna/
  README.md
  pyproject.toml
  requirements.txt
  policytrace/
    __init__.py
    io.py
    preprocessing.py
    keywords.py
    ngrams.py
    dictionaries.py
    entities.py
    networks.py
    clustering.py
    profiles.py
    prompts.py
  examples/
    demo_policy_pipeline.ipynb
    sample_docs/
  outputs/
    sample_keywords.csv
    sample_ngrams.csv
    sample_actor_instrument_edges.csv
    sample_document_clusters.csv
    sample_interview_prompts.csvnt_edges.csv
    sample_interview_prompts.csv
