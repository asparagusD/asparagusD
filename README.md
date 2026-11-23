<div align="center">

# Naufel Aurnob

**ML engineer and researcher building AI for hardware design**

Graph neural networks for electromagnetics · LLM agents for RTL and EDA · Applied ML from data to deployed demo

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/naufel-rahman-60979632a)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aurnobnaufel038@gmail.com)
[![GraphPatch demo](https://img.shields.io/badge/Live_demo-GraphPatch-2C3E50?style=flat-square)](https://asparagusd.github.io/graphpatch/)
[![ReadFocus demo](https://img.shields.io/badge/Live_demo-ReadFocus-2C3E50?style=flat-square)](https://readfocus-lake.vercel.app)

</div>

---

## About

I work at the intersection of **machine learning** and **VLSI / chip design automation**. My focus is making hardware workflows smarter: catching bugs earlier, explaining design decisions, and shortening the loop between RTL intent and physical implementation.

What you will find in my repositories:

- **Research carried through to a product.** Models are trained, benchmarked against published baselines with confidence intervals, then shipped as something you can open in a browser.
- **Agentic systems that use real tools.** LLM agents that call simulators, parse waveforms, query vector stores, and loop until the job is done.
- **Honest engineering.** Pre-registered evaluation, reproducibility checks, tests, and READMEs that state what a project does *not* do.

Open to roles and collaborations in **AI for EDA, applied ML research, and LLM agent engineering**.

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 📡 [GraphPatch](https://github.com/asparagusD/graphpatch)

**A GNN that replaces full-wave EM simulation with a millisecond forward pass.**

Predicts the full |S11| spectrum (201 points, 1–4 GHz) of a pixelated microstrip patch antenna directly from its metal pattern.

- **One 587k-parameter GATv2** covers five grid resolutions, where the published CNN baseline needs a separate 43M–524M parameter model per grid
- **Lower error on 4 of 5 grids**, confirmed with paired bootstrap 95% intervals on held-out test sets
- Trained on **~127k full-wave simulated antennas** with replay-based fine-tuning across grids
- **Runs in the browser** via ONNX Runtime Web: ~14 ms per prediction, matching the PyTorch reference to within 2.2e-5 dB
- Paper in preparation for an IEEE journal

`PyTorch` `PyTorch Geometric` `GATv2` `ONNX` `React` `TypeScript`

**[Try the live demo →](https://asparagusd.github.io/graphpatch/)**

</td>
<td width="50%" valign="top">

### 🔧 [RTL Agent Pipeline](https://github.com/asparagusD/rtl-code-automata)

**An agentic CLI that takes a plain-English spec to linted, simulated, debugged Verilog.**

Automates the spec → RTL → lint → simulate stages of the chip design flow with ReAct tool-calling agents.

- **Generate:** English spec to Verilog RTL plus a cocotb testbench
- **Review:** runs Icarus Verilog, feeds errors to the LLM, patches the file, loops until clean
- **Debug:** parses VCD waveforms, detects X/Z states, stuck signals, glitches and missing resets, then maps each to an RTL line
- **Single command, end to end:** generation, compile, simulation and waveform debugging with no manual steps
- Found an underflow wrap-around bug in a generated counter with exact timestamp, RTL line and root cause

`Python` `Verilog` `Icarus Verilog` `LLM agents` `ReAct` `OpenRouter`

**[View the repository →](https://github.com/asparagusD/rtl-code-automata)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📖 [ReadFocus](https://github.com/asparagusD/readfocus)

**A full-stack, multi-agent app that turns any book into an adaptive reading programme.**

Upload a PDF or EPUB; the system schedules sessions, sets timed comprehension tests, grades written answers and adapts the next session to your performance.

- **Five-agent LangGraph pipeline:** orchestrator, planner, test generator, evaluator, optimizer
- **RAG over reading history** with pgvector so questions connect earlier and current chapters
- **Built for zero wait:** background ingestion, pre-generated questions and concurrent answer grading
- Supabase auth with row-level security on every table; Dockerised with CI

`FastAPI` `LangGraph` `React` `Supabase` `pgvector` `Docker`

**[Try the live app →](https://readfocus-lake.vercel.app)**

</td>
<td width="50%" valign="top">

### 🗣️ [boinga-translator](https://github.com/asparagusD/boinga-translator)

**Text-to-speech for Chittagonian, a low-resource language with almost no speech tooling.**

Fine-tunes a pretrained Bangla VITS voice on ~8 hours of Chittagonian speech (7,506 clips), as a reproducible end-to-end pipeline.

- **Preferred over the baseline on 82% of prompts** in a blind listening test, and closer to the real recordings on 20 of 20 prompts by mel-cepstral distortion
- **Complete `boinga` CLI** covering data audit, speaker clustering, training, checkpoint ranking, evaluation and a Gradio demo
- **Gated pipeline:** seven documented go/no-go decisions, resumable training, tested with pytest and enforced by git hooks
- Clearly scoped as a proof of concept, with limitations documented

`PyTorch` `VITS` `Coqui TTS` `Gradio` `pytest`

**[View the repository →](https://github.com/asparagusD/boinga-translator)**

</td>
</tr>
</table>

---

## Tech Stack

**Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square&logo=pyg&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**LLMs & Agents**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-CC785C?style=flat-square&logo=anthropic&logoColor=white)
![RAG](https://img.shields.io/badge/RAG_·_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Hardware & EDA**

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-A8235A?style=flat-square)
![Icarus Verilog](https://img.shields.io/badge/Icarus_Verilog-8B0000?style=flat-square)
![Yosys](https://img.shields.io/badge/Yosys-4A90D9?style=flat-square)
![OpenROAD](https://img.shields.io/badge/OpenROAD-2C3E50?style=flat-square)
![SPICE](https://img.shields.io/badge/SPICE-6C3483?style=flat-square)

**Full Stack & Tooling**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Areas of Interest

- **AI for EDA** — agentic tooling for RTL analysis, synthesis, and physical design
- **ML surrogates for physics** — graph neural networks that stand in for expensive simulation
- **LLM reasoning over structured code** — AST-grounded prompting, tool-use agents
- **Open-source silicon** — OpenROAD, Yosys, Sky130 PDK ecosystem
- **Hardware security** — RTL-level vulnerability patterns

---

<div align="center">

## Get in Touch

I'm always up for a conversation about AI × hardware, open-source EDA, or agentic systems.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/naufel-rahman-60979632a)
[![Email](https://img.shields.io/badge/Email-aurnobnaufel038@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aurnobnaufel038@gmail.com)

</div>
