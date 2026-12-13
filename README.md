# Building Energy Evidence Assistant

A GenAI assistant for building energy advice, built on the **ASHRAE Great Energy Predictor III** dataset. People ask questions in plain English. Python tools do the calculations, and **Qwen3.5-2B** (Apache-2.0, 2 B parameters) explains the results. Every answer cites numbered evidence, shows its uncertainty and asks for information the data does not contain.

|You ask…|The system…|The language model…|
|-|-|-|
|"Summarise this building's energy use."|Retrieves the building's profile and consumption statistics|Writes a clear summary, including patterns and gaps|
|"Which periods need investigating?"|Compares readings with a weather-adjusted baseline and flags unusual periods|Explains them and suggests questions, **without claiming a cause**|
|"How does it compare with similar buildings?"|Picks a peer group and calculates percentiles|Explains the comparison and its limitations|
|"What improvements should I consider?"|Retrieves matching guidance from a small, verified collection|Discusses measures and **asks for missing building details**|
|"Would replacing the heating system save money?"|Detects that a savings estimate is being requested|Says what it **cannot** estimate yet and lists the information it needs|
|"Prepare a report for an energy adviser."|Combines profile, analysis, evidence and open questions|Writes the executive summary of a downloadable report|

The interface includes a compact building selector beside the question composer, a chat with evidence and charts, and a choice between verified template answers and local in-browser generation.

## What makes it trustworthy

These features address the Rivne use-case requirements: visible uncertainty, traceable explanations, and approved calculation logic for numerical estimates.

* **Approved calculation logic.** All figures come from `notebooks/ashrae\_evidence.py`, which notebook 02 runs. The LLM never does arithmetic.
* **Traceable explanations.** Each tool returns numbered evidence items (`E1`… for records and calculations, `G1`… for guidance) with their source and method. Answers cite them, and clicking a citation opens the record.
* **Visible uncertainty.** Every baseline reports its ASHRAE Guideline 14 CV(RMSE) and NMBE. Flagged periods carry an expected range and a confidence level, and peer comparisons list their limitations. Unit status (verified / converted / unverified) is shown too.
* **Verification on every answer.** Each number in the answer must match the evidence pack and each citation must exist. When information is missing, the answer must say so. Answers that fail are flagged, and the approved template answer is one click away.
* **Measured.** The `/evaluation` page re-runs a test suite generated from the data. It checks the building, analysis, period and meter, whether the calculated figure is reproduced, numeric faithfulness, citation validity and coverage, and whether missing information is acknowledged.

## Architecture

```mermaid
flowchart LR
  subgraph Colab
    K\[(Kaggle: ASHRAE GEPIII)] --> N1\[01 leaderboard model<br/>XGBoost + CatBoost GPU]
    K --> N2\[02 evidence builder<br/>TOWT baseline, G14, anomalies, peers]
    N1 -. out-of-fold predictions .-> N2
  end
  N2 -->|assistant\_data.json| R\[(GitHub repo)]
  G\[guidance.json<br/>verified sources] --> R
  R -->|auto deploy| V\[Vercel: Next.js]
  V --> RT\[Router: intent, building, period, meter]
  RT --> T\[Tools → evidence pack E1…, G1…]
  T --> TPL\[Approved template answer]
  T --> P\[Prompt with evidence]
  P --> S\[Qwen3.5-2B server<br/>HF Space / Ollama / vLLM]
  P --> B\[Qwen3.5-2B in browser<br/>Transformers.js + WebGPU]
  S --> VER\[Verifier: numbers, citations, missing info]
  B --> VER
  TPL --> VER
  VER --> UI\[Chat · evidence panel · charts · report]
```



## Evaluation

* **Assistant (live):** `/evaluation`, or `npm run eval`, generates around 88 questions from the evidence file, including paraphrases, follow-ups that rely on context, months and seasons, unknown buildings, out-of-range years and savings questions, and scores them on the checks above.
* **Language model:** `LLM\_BASE\_URL=… npm run eval -- --llm` asks the same questions through Qwen3.5-2B and writes `data/llm\_eval\_results.json`. Commit it and the evaluation page shows Qwen's scores next to the template baseline.
* **Prediction model:** notebook 01 writes `cv\_report.csv`, `validation\_report.csv` (leak RMSLE per model and meter) and `model\_summary.json`.
* **Baseline model:** per building and meter, ASHRAE Guideline 14 CV(RMSE) and NMBE on out-of-sample, month-cross-fitted predictions.

## 

## Project structure

```
app/                 Next.js App Router: pages (JSX) and API routes (TypeScript)
  api/chat           route → tools → evidence → (LLM stream) → verification, as NDJSON
  api/report         structured consultation report (markdown/HTML/PDF via print)
  api/eval           live evaluation suite
components/          chat, evidence panel, SVG charts, report modal, model picker
lib/                 router, tools, evidence pack, templates, verifier, LLM client, eval (TypeScript)
public/qwen-worker.js  in-browser Qwen3.5 (Transformers.js + WebGPU)
data/                assistant\_data.json (from notebook 02), guidance.json (verified cards)
notebooks/           01 leaderboard · 02 evidence builder · 03 Colab Qwen endpoint · ashrae\_evidence.py
llm-server/          Hugging Face Space (llama.cpp) serving Qwen3.5-2B with an API key
eval/                CLI evaluation (template or LLM)
```

## Credits

ASHRAE GEPIII data (Kaggle) · Building Data Genome 2 (units) · LBNL TOWT baseline (Mathieu et al., 2011) · Qwen3.5-2B (Qwen team, Apache-2.0) · Transformers.js (Hugging Face) · llama.cpp.

## 

