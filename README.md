# policytrace_sna

A lightweight Python prototype for extracting structured signals from policy documents.

This project analyzes policy documents through keyword extraction, n-gram analysis, actor/instrument matching, document clustering, and co-occurrence networks. The goal is not automated policy scoring, but reproducible policy signal extraction for expert interpretation, stakeholder mapping, and pre-interview preparation.

## Planned pipeline

1. Load policy documents
2. Clean and normalize text
3. Extract keywords and n-grams
4. Match actors and policy instruments
5. Build co-occurrence networks
6. Cluster documents
7. Generate functional profiles
8. Produce pre-interview prompts

## Design principle

PolicyTrace does not measure policy capability directly.  
It extracts documentary signals that can help researchers decide where to look, whom to ask, and what to verify.

## Project structure

```text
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
    sample_interview_prompts.csv
