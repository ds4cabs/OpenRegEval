# Why OpenRegEval Matters

## The Problem
LLMs are increasingly used to summarize, search, and reason about FDA drug labels, but there is no shared, public, regulatory-grounded benchmark for measuring whether they get the high-stakes parts right — contraindications, warnings, adverse reactions, dosage. The result: every team rolls its own ad-hoc eval, hallucinated label content slips through, and there is no apples-to-apples way to tell if a fine-tune actually helped.

## What OpenRegEval Does
Turns LLM regulatory evaluation into a structured, reproducible workflow. A run takes a drug set and 2–3 model variants and returns a side-by-side scorecard with grounding accuracy, citation accuracy, refusal calibration, and a hallucination-auditor report — all anchored to openFDA and DailyMed source passages. Every claim is sourced; every score is reproducible.

## Who Benefits
- Pharma medical-affairs teams adopting LLM tooling against regulated content
- Model developers evaluating LoRA fine-tunes on label corpora
- Regulatory-informatics researchers needing a public benchmark to cite
- Safety reviewers vetting LLM outputs before they reach clinicians or patients

## Why Now
openFDA and DailyMed expose structured label content via public APIs, PEFT/LoRA has made domain fine-tuning cheap, and the open-weights LLaMA family makes head-to-head comparison practical on a single GPU. The integration problem — benchmark + grounded retrieval + scoring + auditor in one pipeline — is exactly what an agent-orchestrated workflow solves.

## The Bigger Picture
Bad LLM behavior on a drug label is not a UX bug — it is a patient-safety bug. Cheap, reproducible regulatory evaluation lowers the cost of catching it before deployment, and a public benchmark gives the field a shared yardstick instead of private spreadsheets. OpenRegEval is one piece of the trust infrastructure that lets clinical and regulatory teams adopt LLMs responsibly.
