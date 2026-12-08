<div align="center">

# Naufel Rahman

**Machine learning engineer and software developer**

Graph neural networks · LLM agents and RAG · Developer tools in Python, TypeScript and Rust

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/naufel-rahman-60979632a)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aurnobnaufel038@gmail.com)
[![GraphPatch demo](https://img.shields.io/badge/Live_demo-GraphPatch-2C3E50?style=flat-square)](https://asparagusd.github.io/graphpatch/)
[![ReadFocus demo](https://img.shields.io/badge/Live_demo-ReadFocus-2C3E50?style=flat-square)](https://readfocus-lake.vercel.app)
[![PRScope demo](https://img.shields.io/badge/Live_demo-PRScope-2C3E50?style=flat-square)](https://asparagusd.github.io/PRScope/)

</div>

---

## About

I build **machine learning systems** and the **software around them**. That covers training and benchmarking models, wiring LLM agents to real tools, and shipping the result as something people can open and use: a web app, a GitHub Action, a desktop installer.

What you will find in my repositories:

- **Research carried through to a product.** Models are trained, benchmarked against published baselines with confidence intervals, then shipped as something you can open in a browser.
- **Agentic and full-stack AI systems.** LangGraph pipelines, retrieval over pgvector, local embedding models, and LLM agents that call tools and loop until the job is done.
- **Developer tools built to be trusted.** Static analysis, API documentation and system utilities that show the evidence behind every claim, run offline, and treat their input as hostile.
- **Honest engineering.** Specifications and decision records, property and end-to-end tests, threat models, and READMEs that state what a project does *not* do.

Open to roles and collaborations in **applied ML, LLM agent engineering and software engineering**.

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
- **Runs in the browser** via ONNX Runtime Web: from ~14 ms per prediction, matching the PyTorch reference to within 2.2e-5 dB
- Paper in preparation for an IEEE journal

`PyTorch` `PyTorch Geometric` `GATv2` `ONNX` `React` `TypeScript`

**[Try the live demo →](https://asparagusd.github.io/graphpatch/)**

</td>
<td width="50%" valign="top">

### 📖 [ReadFocus](https://github.com/asparagusD/readfocus)

**A full-stack reading app that quizzes you on the pages you have read and tracks which ideas you hold.**

Upload a PDF, EPUB, Markdown file or notebook; read it in a full-featured reader, take quizzes built from the book's own sentences, and get written answers graded by meaning.

- **LangGraph pipeline of policy-driven agents** (test generator, evaluator, knowledge tracing, optimizer), with every decision stored alongside its inputs and reason
- **Local NLP at $0 API cost:** CPU embeddings (all-MiniLM-L6-v2 via ONNX), key-concept extraction, semantic grading and rule-based knowledge tracing with spaced review
- **"Steve", an optional Gemini study assistant** that explains passages, equations and figures and cites the page, behind explicit consent
- Highlights, an Excalidraw notebook, focus mode, XP, streaks and weekly leagues
- Supabase Postgres with pgvector and row-level security on every table; **2,000+ backend tests and 300+ Playwright end-to-end tests**; Dockerised with CI

`FastAPI` `LangGraph` `React` `Supabase` `pgvector` `Gemini` `Docker`

**[Try the live app →](https://readfocus-lake.vercel.app)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [PRScope](https://github.com/asparagusD/PRScope)

**A GitHub Action and Python CLI that shows how far a pull request reaches through your codebase.**

Reads a pull request's Python imports without running any code, then posts one comment: which modules depend on the change, through which chain, which tests are related, and a 0–100 potential impact score.

- **Explainable by design:** every link is labelled confirmed, conditional, heuristic or not analysed, and `prscope why <file>` prints the exact import chain
- **Hostile-input security model:** parses with `ast` only, never uses `pull_request_target`, needs no secrets, and splits analysis from commenting so fork pull requests are safe
- **Zero runtime dependencies**, typed with mypy, tested with golden files and Hypothesis property tests against an oracle, and run on its own pull requests
- Ships an interactive single-file HTML explorer and a documentation site

`Python` `AST` `GitHub Actions` `Hypothesis` `Astro` `Svelte` `TypeScript`

**[See the docs and live demo →](https://asparagusd.github.io/PRScope/)**

</td>
<td width="50%" valign="top">

### 🏺 [API Archaeologist](https://github.com/asparagusD/api-archaeologist)

**A desktop app that turns a browser network log into API documentation.**

Opens a HAR file, groups the captured requests into endpoints, infers path templates, parameters and JSON schemas, and exports OpenAPI 3.1 (JSON and YAML) and Markdown.

- **Observed and inferred are kept apart:** every claim carries its evidence (`3 of 3` samples) and traces back to the request it came from; nothing is invented
- **Secrets are withheld everywhere:** rule-based redaction of credentials, cookies and token-like values on screen and in every export
- **Fully offline:** no network requests, telemetry, account or AI service; analysis runs in a separate worker
- Backed by 40+ architecture decision records, a threat model, property tests and Playwright end-to-end tests

`TypeScript` `React` `Tauri` `Rust` `OpenAPI 3.1` `Vitest`

**[View the repository →](https://github.com/asparagusD/api-archaeologist)**

</td>
</tr>
<tr>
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
<td width="50%" valign="top">

### 🔌 [PortSleuth](https://github.com/asparagusD/portsleuth)

**A Windows desktop tool that shows which program is holding the port you need.**

Lists every listening TCP port with the process that owns it (name, PID, user, executable path), with search, filters and auto-refresh.

- **Rust backend** reading the Windows socket table directly, with a React and TypeScript interface in Tauri
- **Safe by construction:** ending a process is always confirmed, the PID's identity is re-checked first, and critical system processes are protected
- **Normal user rights only:** never elevates, and says "Unavailable" with the reason instead of guessing
- No telemetry or network code; keyboard and screen-reader support

`Rust` `Tauri` `React` `TypeScript` `Tailwind CSS` `Win32 API`

**[View the repository →](https://github.com/asparagusD/portsleuth)**

</td>
</tr>
</table>

### More projects

- **[RTL Agent Pipeline](https://github.com/asparagusD/rtl-code-automata)** — ReAct tool-calling agents that take a plain-English spec to linted, simulated Verilog, then debug the waveform and map each anomaly to a line of code. `Python` `LLM agents` `OpenRouter`
- **[deep-ml-solutions](https://github.com/asparagusD/deep-ml-solutions)** — hand-written solutions to Deep-ML problems in linear algebra, probability, ML fundamentals and SQL, with an [interactive portfolio](https://asparagusD.github.io/deep-ml-solutions/). `Python`
- **[algomap](https://github.com/asparagusD/algomap)** — data structures and algorithms practice organised by pattern: sliding window, two pointers, binary search, trees and more. `Python`

---

## Open-Source Contributions

- **[forest](https://github.com/mikamikasuki/forest/commits?author=asparagusD)** — a research agent for long-horizon science. Three merged fixes: serialising arXiv requests across threads and processes, neutralising spreadsheet formulas in CSV export, and cleaning Docker timestamps out of container logs. `Python`
- **[zeus-core](https://github.com/Vernesystems/zeus-core/commits?author=asparagusD)** — a segmented, resumable transfer engine in Rust. 22 commits across HTTP resume handling, the journal, filename sanitisation, concurrency control and CI. `Rust`
- **[dynodoc-engine](https://github.com/Vernesystems/dynodoc-engine/commits?author=asparagusD)** — semantic version control for structured documents. Fixes to text diffs and three-way merging, the DOCX and spreadsheet readers, API validation, and dependency security advisories. `Rust` `PostgreSQL`

---

## Tech Stack

**Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square&logo=pyg&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**LLMs & Agents**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=flat-square)
![RAG](https://img.shields.io/badge/RAG_·_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Languages & Frameworks**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Data, Testing & Tooling**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Also:** Verilog and SystemVerilog with Icarus Verilog, for digital design work.

---

## Areas of Interest

- **ML surrogates for physics** — graph neural networks that stand in for expensive simulation
- **Reliable LLM agents** — tool use, retrieval, and decisions that are logged and can be explained
- **Low-resource speech and language** — getting useful models out of small datasets
- **Developer tooling** — static analysis, code review and API documentation that show their evidence
- **AI for hardware design** — applying the above to RTL and chip design flows

---

<div align="center">

## Get in Touch

I'm always up for a conversation about applied ML, agentic systems or developer tools.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/naufel-rahman-60979632a)
[![Email](https://img.shields.io/badge/Email-aurnobnaufel038@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aurnobnaufel038@gmail.com)

</div>
