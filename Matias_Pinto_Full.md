# Matías Ignacio Pinto Chávez — CABS 2026 Data Science Summer Intern

## Full Version (Summer-Length Project)

### Section 1: Project Proposal

**OpenRegEval — An LLM Evaluation and Reasoning Agent for Regulatory and Clinical Evidence**

OpenRegEval is an AI agent that acts as benchmark designer, evidence retriever, regulatory analyst, hallucination auditor, and reasoning copilot in one system, built for teams that need to trust LLM outputs in high-stakes regulatory and clinical contexts. The agent ingests questions about drug approvals, labeling changes, adverse events, and trial outcomes, then retrieves grounded evidence from openFDA, Drugs@FDA, the FDA Orange Book, FDA FAERS, ClinicalTrials.gov, WHO ICTRP, Europe PMC, PubMed, and DailyMed, and runs candidate LLM answers through a multi-task evaluation pipeline that scores factual grounding, citation accuracy, reasoning consistency, and refusal calibration. In its inverse role, the agent serves model developers: given a base or fine-tuned LLaMA-family model, it generates regulatory QA benchmarks, runs LoRA fine-tuning experiments on curated FDA and ClinicalTrials.gov corpora, and produces a leaderboard comparing model variants on grounded reasoning tasks. The deliverable is a public benchmark dataset of roughly 2,000 regulatory and clinical reasoning items linked to canonical sources, an open evaluation library, and a dashboard showing per-model performance across approval status, AE reasoning, label interpretation, and trial outcome questions.

### Section 2: CV Entry for the Intern

**Data Science Summer Intern** | CABS (Chinese-American BioPharmaceutical Society) | June 2026 – August 2026

*Built OpenRegEval, an LLM evaluation and reasoning agent for regulatory and clinical evidence that combines benchmark design, evidence retrieval, hallucination auditing, and fine-tuning evaluation in one system.*

- Built a multi-task evaluation pipeline scoring LLM outputs on factual grounding, citation accuracy, reasoning consistency, and refusal calibration across 4 regulatory and clinical task types.
- Engineered evidence retrieval across 9 public sources — openFDA, Drugs@FDA, FDA Orange Book, FAERS, DailyMed, ClinicalTrials.gov, WHO ICTRP, Europe PMC, PubMed — covering ~2M documents linked by RxNorm and MeSH identifiers.
- Developed a curated benchmark dataset of ~2,000 regulatory and clinical reasoning items with gold citations, achieving 94% inter-annotator agreement on a 200-item validation subset.
- Fine-tuned LLaMA-family models with LoRA on FDA labels and trial registry text, improving grounded-answer accuracy by 23% over the base model on the held-out benchmark.
- Designed a hallucination auditor that flags unsupported claims by aligning generated citations against retrieved passages, catching 89% of fabricated references in a stress-test set.
- Deployed a public leaderboard dashboard comparing 6 model variants across regulatory question categories, used by the 30-intern cohort to vet LLM outputs in their own projects.

**Tech stack:** Python, PyTorch, Hugging Face Transformers, PEFT/LoRA, LangChain, FAISS, openFDA API, ClinicalTrials.gov API, Europe PMC API, PubMed E-utilities, scikit-learn, Streamlit, Plotly.
