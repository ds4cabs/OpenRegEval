# OpenRegEval — MVP Version (Gemini AI Agent · Interactive Dashboard)

**Intern:** Matías Ignacio Pinto Chávez
**Level:** Graduate-level, Advanced Python (LLM evaluation and fine-tuning experience)
**Timeline:** 2 weeks (~40 hours)
**Paradigm:** **Interactive Dashboard** — Streamlit comparator with model-variant selector, label-section filters, and side-by-side scorecards.
**Database count:** **2** (FDA-label reasoning is the focus; openFDA and DailyMed jointly cover the structured label surface needed for the benchmark).

---

## The Agent

**What the agent does (autonomous workflow on click):** User picks a drug set and 2–3 LLM variants. Pressing "Run evaluation" triggers an autonomous Gemini workflow that pulls structured label data, generates grounded QA items, scores candidate answers for factual grounding and citation accuracy, and writes a Markdown scorecard plus per-category accuracy plots to the dashboard.

**Input:** Drug list (default: 50 widely-prescribed drugs) + selected LLM variants (e.g., base LLaMA-3 8B, LoRA-tuned variant) + label-section filter.
**Output:** Per-model scorecard across five label-section categories — indications, contraindications, warnings, adverse reactions, dosage — with grounding accuracy, citation accuracy, and refusal calibration. Saved to `runs/{run_id}.md` plus a CSV of per-item results.

**Tools (2 public databases):**

1. `get_openfda_label(drug_name)` — **openFDA Drug Labeling API**: structured FDA label sections.
2. `get_dailymed_label(drug_name)` — **DailyMed API**: full structured prescribing label as a redundancy/coverage check for openFDA gaps.

Plus computation utilities: `build_qa_benchmark(passages, section)`, `score_grounding(answer, source)`, `score_citation(answer, source)`, `audit_hallucination(answer, retrieved)`, and a `lora_finetune(corpus)` wrapper around PEFT for the LoRA variant.

**Example runs (≥3):**

- *Input:* 50-drug set, models = [base LLaMA-3 8B, LoRA-tuned LLaMA-3 8B], all 5 label sections. *Output:* scorecard showing LoRA variant +18% grounded-answer accuracy and -22% hallucination rate vs. base.
- *Input:* 10-drug cardiometabolic subset, models = [GPT-4o-mini, base LLaMA-3 8B], section = warnings + contraindications. *Output:* per-section accuracy, citation precision, and refusal-calibration table.
- *Input:* stress test — 50-item adversarial subset designed to elicit unsupported citations. *Output:* hallucination-auditor report flagging unsupported claims with 85% precision.

---

## Week-by-Week

**Week 1 (~20h):** Build 2 tool functions; pull labels for 50 drugs; parse 5 label sections into ~1,500 grounded passages; generate ~300 QA items with gold citations; manually validate a 60-item subset.
**Week 2 (~20h):** Clone dashboard sub-template; wire Gemini agent + scoring pipeline + hallucination auditor; run LoRA fine-tune on label corpus; build Streamlit scorecard view; record 2-min demo.

## What's OUT

The full 9-source pipeline (Drugs@FDA, Orange Book, FAERS, ClinicalTrials.gov, WHO ICTRP, Europe PMC, PubMed), 2,000-item benchmark, 6-model leaderboard, RxNorm/MeSH cross-linking, and inter-annotator agreement studies — all reserved for the summer-length version.

## Stretch Goals

- 3rd tool: `get_pubmed_evidence(drug, indication)` — **PubMed E-utilities** for cross-checking adverse-reaction claims against literature.
- Per-section refusal-calibration plot (Brier score) for each model variant.

## Realistic CV Entry

*Built OpenRegEval, a working interactive Streamlit dashboard with an autonomous Gemini AI agent that benchmarks LLM reasoning on FDA drug-label content across grounding, citation, and refusal tasks.*

- Wrapped 2 public-database tools (openFDA Drug Labeling, DailyMed) plus PEFT/LoRA fine-tuning and a multi-task scoring pipeline into a Gemini agent using `google-generativeai` automatic function calling.
- Delivered a ~300-item regulatory QA benchmark with gold citations and a side-by-side scorecard comparing 2–3 LLM variants across 5 FDA-label sections.

## Tech Stack

Python, `google-generativeai`, Streamlit, PyTorch, Hugging Face Transformers, PEFT/LoRA, pandas, scikit-learn, matplotlib, openFDA Drug Labeling API, DailyMed API.

---

## Shared Agent Skeleton (three paradigms, one Gemini primitive)

Every intern's agent uses Gemini's automatic function calling, but the interface layer differs by paradigm. The cohort uses **one starter repo with three sub-templates** that interns clone in week 1:

- **Dossier-generator template** — CLI script: takes structured args, runs the agent workflow autonomously, writes `*.md` + `*.json` to disk. Used by Beyza, Chin Hung, Christina, Shucheng, Xiaoxue.
- **Dashboard template** — Streamlit page with selectors and tables; the agent is invoked on button-click for specific synthesis tasks. Used by Aaron, Jason, Shawn, Matías.
- **Computation-engine template** — Streamlit form (or CLI) that takes structured analytical inputs, runs the agent workflow, produces a downloadable analytical report with plots. Used by Reuben, Kening, Natalie.

**Why no chat interfaces?** Scientists need reproducible, shareable artifacts. The agent dimension (Gemini-as-orchestrator, autonomous tool-calling across multiple public databases, synthesis across sources) is preserved in all three paradigms; only the deliverable shape changes.

**Christina** (OpenRepurpose evidence-and-validation module) owns the starter repo with all three sub-templates. The shared repo should also include pre-built wrappers for the most heavily-used databases (ChEMBL, openFDA FAERS, Open Targets, ClinVar) so multiple interns don't redo the same boilerplate.

### Reference snippet — Gemini function calling (same across all three paradigms)

```python
import google.generativeai as genai
import os
genai.configure(api_key=os.environ["GEMINI_API_KEY"])

def my_tool(arg: str) -> dict:
    """One-line docstring Gemini uses to decide when to call this tool."""
    return {"result": ...}

model = genai.GenerativeModel(
    model_name="gemini-2.5-flash",
    tools=[my_tool, other_tool, ...],   # 4-8 tools per agent
    system_instruction=open("system_prompt.md").read(),
)
chat = model.start_chat(enable_automatic_function_calling=True)
response = chat.send_message("structured request — one shot, not a conversation")
```
