# Awesome AI Research Tools (2026) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![GitHub Stars](https://img.shields.io/github/stars/mahmoudsajjadi/awesome-ai-research-tools?style=social)](https://github.com/mahmoudsajjadi/awesome-ai-research-tools/stargazers) [![Link Health](https://github.com/mahmoudsajjadi/awesome-ai-research-tools/actions/workflows/awesome-bot.yml/badge.svg)](https://github.com/mahmoudsajjadi/awesome-ai-research-tools/actions/workflows/awesome-bot.yml) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Tiered Roadmap](https://img.shields.io/badge/Roadmap-Discovery_to_Autonomous-purple.svg)](#-choose-your-research-path-progressive-roadmap)

> **`awesome-ai-research-tools`** is the authoritative, curated catalog of state-of-the-art **Awesome AI Research Tools (2026)**, scientific literature discovery engines, citation synthesis graphs, LaTeX equation workflows, and computational reproducibility frameworks — authored and maintained by [**Mahmoud Sajjadi**](https://github.com/mahmoudsajjadi) (explore [**Academic Research Hub & Publications**](https://mahmoudsajjadi.github.io/research-hub.html)).

> 🏛️ **Academic Research Hub & Publications:** [**Explore Mahmoud Sajjadi's Research Hub & 1-Click BibTeX Citations**](https://mahmoudsajjadi.github.io/research-hub.html)  
> ⚡ **Newly Published Research Spotlight (Oct 2026):** [**Sustainable Smart Grid Resilience and Renewable Integration Using Multi-Agent Reinforcement Learning (*MDPI Sustainability*, 18(20), 10574)**](https://www.mdpi.com/2071-1050/18/20/10574) • [**📥 Official PDF**](https://www.mdpi.com/2071-1050/18/20/10574/pdf) • [**DOI: 10.3390/su182010574**](https://doi.org/10.3390/su182010574)  
> 🌐 **Interactive Web Directory & Benchmarks:** [**Launch the 2026 Academic Research Stack Navigator**](https://mahmoudsajjadi.github.io/awesome-ai-research-tools/)  
> 🔍 **2026 Head-to-Head Comparisons:** [**Consensus vs. Elicit vs. SciSpace vs. Scite**](https://mahmoudsajjadi.github.io/awesome-ai-research-tools/comparisons/consensus-vs-elicit-vs-scispace-2026.html) • [**Best AI LaTeX & Equation OCR Tools**](https://mahmoudsajjadi.github.io/awesome-ai-research-tools/comparisons/best-ai-latex-and-academic-writing-tools-2026.html)  
> 💡 **Sister Repository:** Looking for coding agents, local LLMs, and SWE-bench benchmarks? Check out [**Awesome AI Coding Tools (2026 Taxonomy & Benchmarks)**](https://github.com/mahmoudsajjadi/awesome-ai-coding-tools).

---

## ⭐ Why Star This Repository?

- **Tailored for Scientists & Academics:** Evaluated for empirical citation accuracy, hallucination resistance, BibTeX fidelity, and peer-reviewed rigor.
- **End-to-End Scientific Lifecycle:** Structured across the full lifecycle: literature discovery $\rightarrow$ citation synthesis $\rightarrow$ LaTeX manuscript drafting $\rightarrow$ MLOps & reproducible code.
- **Publisher Compliance Ready:** Includes curated checklists for Elsevier, Springer-Nature, IEEE, and ACM generative AI author disclosure rules.
- **100% Open & Community Maintained:** Actively monitored for active repositories, preprint tools, and reproducible computational workflows.

---

## 🗺 Choose Your Research Path: Progressive Roadmap

```mermaid
flowchart TD
    Start["What is your research workflow goal?"] --> Q1{"What do you need?"}
    
    Q1 -->|"Fast literature review & paper understanding"| L1["🌱 Tier 1: Discovery & Reading<br/>Consensus, Elicit, Semantic Scholar, NotebookLM<br/>• Semantic search over millions of papers<br/>• Instant PDF synthesis & equation explanations"]
    
    Q1 -->|"Manuscript drafting & LaTeX typesetting"| L2["⚡ Tier 2: Writing & Equations<br/>LaTeX-OCR, Paperpal, Writefull, Overleaf<br/>• Screen clipping math to LaTeX code<br/>• Academic tone & grammar validation"]
    
    Q1 -->|"Reproducible code, MLOps & Autonomous Agents"| L3["🔬 Tier 3: Reproducibility & Autonomous Agents<br/>Weights & Biases, MLflow, Zenodo, STORM<br/>• Experiment tracking & model registries<br/>• Autonomous research synthesis loops"]

    style L1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style L2 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style L3 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
```

---

## 📑 Contents

- [Literature Discovery & Semantic Search](#-literature-discovery--semantic-search)
- [Citation Graphs & Prior Art Mapping](#-citation-graphs--prior-art-mapping)
- [Paper Reading & Deep Synthesis](#-paper-reading--deep-synthesis)
- [Writing, LaTeX & Academic Grammar](#-writing-latex--academic-grammar)
- [Experiment Tracking & MLOps](#-experiment-tracking--mlops)
- [Paper-to-Code & Reproducibility](#-paper-to-code--reproducibility)
- [Scientific Diagrams & Data Visualization](#-scientific-diagrams--data-visualization)
- [Autonomous Research Agents](#-autonomous-research-agents)
- [End-to-End Research Systems](#-end-to-end-research-systems)
- [Comparison Matrix](#-tool-comparison-matrix)
- [Contributing](#-contributing)

---

## 🔍 Literature Discovery & Semantic Search

Tools that replace brittle keyword queries with semantic vector search and claim extraction.

- [AI K-Stock Data](https://aikstockdata.com/en/api) — [OSS] Free, keyless public dataset, JSON/CSV API, and remote Streamable HTTP MCP server (`https://mcp.aikstockdata.com/mcp`) for empirical Korean equity and corporate-disclosure research across KOSPI, KOSDAQ, and KONEX: T+1 settled FSC closing prices, minute-stamped DART filings, periodic earnings, and post-filing price-path tables (MIT code; non-commercial data use with attribution; no live quotes or ETFs).
- [AI Science Tracker](https://aisciencetracker.org/) — Free, open-source (CC BY 4.0) catalog of source-linked scientific results enabled by AI, with evidence levels, open research questions from recent papers, CSV/JSON/API exports and a read-only MCP server.
- [Consensus](https://consensus.app/) — AI search engine extracting empirical consensus and findings directly from peer-reviewed scientific papers.
- [Elicit](https://elicit.com/) — AI research assistant using language models to automate literature reviews, synthesize summaries, and extract structured data columns from PDFs.
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — [OSS] Free, CC BY 4.0 multilingual clinical knowledge hub featuring five `SKILL.md` research/evidence skills, a zero-auth read-only Remote MCP server (11 medical and calculator tools), and a Zenodo-archived reference (`10.5281/zenodo.25181432`).
- [HypePaper](https://hypepaper.app/?utm_source=github&utm_medium=awesome_list&utm_campaign=ai-research-tools) — Builds a knowledge graph for each machine learning subfield from its papers and answers questions with cited sources, with per-paper analyses, benchmark tables and an MCP server. [Freemium]
- [IPtorch](https://iptorch.com/) - Semantic prior-art search and element-by-element claim charts across US (1976+) and EP (1978+) mechanical patents, with a free public remote MCP connector and published 61-case PTAB IPR benchmark.
- [JournalCompass](https://journalcompass.com/) — Free bilingual journal search and AI matcher covering 43,499 journals, with CAS rankings, impact factors, review times, and APCs.
- [Knowra](https://knowra.app/) — Research intelligence layer that sends weekly or monthly briefings audited against the original papers, with full-text paper screening and arXiv and OpenAlex search. [Freemium]
- [Semantic Scholar](https://www.semanticscholar.org/) — Free, AI-backed academic search engine providing citation velocity, influential citations, and automatic TLDRs.
- [Scite.ai](https://scite.ai/) — Smart citation index indicating whether citations support, mention, or contrast with target study findings.
- [Undermind](https://www.undermind.ai/) — Deep exploration agent executing multi-step search loops to uncover obscure and hard-to-find papers.
- [YouTube Transcript AI (Plainprobe)](https://apify.com/plainprobe/youtube-transcript-ai) — Finds where given terms are said in recorded lectures, talks and interviews, from a list of videos, a playlist or a channel, and returns the passage with a link to that second for citation. Reads existing captions only. [Paid, first 100 transcripts free]
- [YouTube Transcript Scraper (Apify)](https://apify.com/johnvc/youtubetranscripts) — Returns timestamped transcripts of YouTube lectures, talks and interviews as JSON through an API or MCP, so recorded talks can be searched and quoted alongside papers. [Freemium]

---

## 🕸 Citation Graphs & Prior Art Mapping

Interactive visualization engines to explore academic ancestry, co-citations, and research trends.

- [Connected Papers](https://www.connectedpapers.com/) — Visual graph generator showing similarity and co-citation clusters for any given paper.
- [Litmaps](https://www.litmaps.com/) — Generates citation timelines and maps to track related literature and receive alerts for new publications.
- [ResearchRabbit](https://www.researchrabbit.ai/) — Spotify-like discovery canvas for papers, authors, and institutional networks.
- [Inciteful](https://inciteful.xyz/) — Free, open-source network analysis tool exploring academic graphs and institutional clusters.

---

## 📖 Paper Reading & Deep Synthesis

Accelerate comprehension of mathematical formulations, dense methodology sections, and supplemental proofs.

- [NotebookLM](https://notebooklm.google/) — Grounded research notebook designed to synthesize multi-source PDFs, extract cross-document citations, and generate structured audio discussions.
- [OpiCalc Research](https://www.opicalc.com/research) — Freemium biomedical research workspace with AI-assisted PDF chat and tools for planning research studies.
- [PDF AI](https://sophoninc.com/pdf-ai) — Freemium research paper reader (iOS, Android, and web) that converts PDFs into structured notes, visual mind maps, and audio podcasts for paper review.
- [SciSpace](https://scispace.com/) — Interactive paper reader providing highlighted explanations for math formulas, complex tables, and domain jargon.
- [ChatPDF](https://www.chatpdf.com/) — Fast, zero-friction conversational interface for querying single research PDFs.
- [Explainpaper](https://www.explainpaper.com/) — Highlight confusing scientific prose to generate instant plain-English explanations.

---

## ✍️ Writing, LaTeX & Academic Grammar

Tools crafted specifically for LaTeX workflows, BibTeX sanitization, and scholarly English editing.

- [Acurio](https://acurio.ch/en) — Freemium citation checker that compares each claim in a thesis or paper (Word, PDF, LaTeX) with the uploaded source PDFs and shows the matching passage and page; the reference existence and retraction check is free (one-time payment for larger documents).
- [Alfred Scholar](https://www.alfredscholar.com/) — Freemium research workspace combining source-cited Q&A across uploaded papers, eight academic research agents, and a live LaTeX manuscript editor with scholarly reference verification (200 free credits/month).
- [Bibby AI](https://trybibby.com/) — Freemium browser-based LaTeX editor with AI drafting, citation search across scholarly databases, and BibTeX validation for research manuscripts.
- [CheckYourDraft](https://checkyourdraft.com/) — Freemium reference checker that verifies the citations in a thesis or paper against eight scholarly databases, flags hallucinated or outdated references, and reviews AI-written passages sentence by sentence (free scan; one-time payment for the full report).
- [LaTeX-OCR (pix2tex)](https://github.com/lukas-blecher/LaTeX-OCR) — Open-source deep learning tool converting images and screen clippings of math equations into clean LaTeX code.
- [Paperpal](https://paperpal.com/) — Academic editing engine trained on millions of peer-reviewed articles to fix syntax, phrasing, and academic tone.
- [Research Partner](https://github.com/mhngu23/research-partner-agent) — [OSS] MIT-licensed self-hosted Discord and Slack bot that reviews a research group member's own paper draft (PDF, Word, LaTeX zip or GitHub link) with a location for every finding. It looks up each cited reference in Crossref, DataCite, OpenAlex and arXiv and needs the owner's own Claude login or API key.
- [Writefull](https://www.writefull.com/) — AI proofreader and sentence palette tailored for research manuscripts and Overleaf integration.
- [Mathpix Snip](https://mathpix.com/) — Industry standard for extracting LaTeX math, markdown, tables, and chemical structures from images and PDFs.
- [Overleaf Toolkit](https://www.overleaf.com/) — Cloud LaTeX editor supporting Git bridges and automated compilation checks.

---

## 📊 Experiment Tracking & MLOps

Ensure absolute reproducibility of model runs, hyperparameter sweeps, and compute logs.

- [Weights & Biases (W&B)](https://wandb.ai/) — Standard platform for tracking ML experiments, dataset versioning, model registries, and system hardware metrics.
- [MLflow](https://mlflow.org/) — Open-source platform managing the full ML lifecycle including experimentation, reproducibility, and deployment.
- [ClearML](https://clear.ml/) — Open-source suite for experiment management, orchestration, data versioning, and remote GPU scheduling.
- [DVC (Data Version Control)](https://dvc.org/) — Git-native data version control and pipeline management for machine learning datasets.
- [MartLLM](https://martllm.com/docs/quickstart) — [Paid] Hosted gateway to 1,400+ chat, image, video, speech and music models on one OpenAI- or Anthropic-compatible endpoint, which quotes a hard price ceiling for each call before it runs so a frozen model id and its cost can both be stated in a methods section.

---

## 💻 Paper-to-Code & Reproducibility

Bridging the gap between theoretical algorithms and working implementations.

- [Papers with Code](https://paperswithcode.com/) — Open platform linking machine learning papers directly to code repositories, datasets, and SOTA leaderboards.
- [Hugging Face Papers](https://huggingface.co/papers) — Daily trending machine learning papers curated by the community with integrated model weights and demo Spaces.
- [Zenodo](https://zenodo.org/) — CERN-backed open repository generating permanent DOIs for research datasets, codebases, and artifacts.
- [Code Ocean](https://codeocean.com/) — Cloud-based computational reproducibility platform executing self-contained compute capsules.
- [NeoMundi Evidence Verify](https://github.com/neomundi-io/neomundi-evidence-gateway) — [OSS] Apache-2.0 command-line tool that checks archive integrity and supported signatures in exported AI evaluation evidence. Researchers can replay its verification checks on a public conformance corpus.
- [PACE (Parity-Aware Compute Evaluation)](https://github.com/mahmoudsajjadi/pace) — Open-source CLI, audited contrast ledger, and [PACE Studio](https://huggingface.co/spaces/sajjadi/pace-studio) workbench for compute-matched multi-agent LLM evaluation ([Hugging Face Paper](https://huggingface.co/papers/2611.17610)).

---

## 🎨 Scientific Diagrams & Data Visualization

Create publication-ready figures, graphical abstracts, and architectural workflows.

- [BioRender](https://www.biorender.com/) — Web platform for building standardized scientific figures, biological pathways, and medical illustrations.
- [BioIcons](https://bioicons.com/) — Free, open-source library of vector scientific illustrations (SVG) under permissive open licenses.
- [DataLumio](https://datalumio.co/) — Freemium web app that turns CSV or Excel study data into charts, descriptive statistics and plain-English summaries, and codes interview transcripts or open-ended survey answers into themes, so survey and thesis projects can be analysed without SPSS or code.
- [Mermaid.js](https://mermaid.js.org/) — Markdown-inspired diagramming tool rendering flowcharts, state diagrams, and sequences directly in code repositories.
- [Excalidraw](https://excalidraw.com/) — Virtual collaborative whiteboard for sketching intuitive system architectures and paper overview figures.
- [PaperBanana](https://paper-banana.org/scientific-figure-generator) — Freemium web app that drafts mechanism diagrams, methodology pipelines and charts from a text description, and can convert a figure to editable SVG for correction in a vector editor.

---

## 🤖 Autonomous Research Agents

Agents that autonomously search the web, formulate hypotheses, and draft literature reviews.

- [STORM (Stanford)](https://github.com/stanford-oval/storm) — LLM system executing internet research to generate Wikipedia-style comprehensive reports with citations.
- [Auto-Researcher](https://github.com/assafelovic/gpt-researcher) — Autonomous agent designed for comprehensive online research on any topic.
- [ChemCrow](https://github.com/ur-whitelab/chemcrow-public) — Chemistry-focused agent integrating computational chemistry tools and synthesis planning.
- [Agon](https://github.com/AutoResearch-Factory/Agon) — Open-source (MIT) Claude Code plugin that runs multi-agent research loops from a bare topic to running experiments. It uses 18 reusable roles and has run in 10+ research fields without code changes.
- [AutoSR](https://autosr.app/) — Free web app and open-source (MIT) [Claude Code plugin](https://github.com/AutoResearch-Factory/AutoSR) for symbolic regression, where proposer and reviewer agents search over research states. It recovered three cp3-bench equations that no published system had solved ([paper](https://arxiv.org/abs/2608.16876)).
- [TheoremOS](https://github.com/HuggingMath/theorem-os) — [OSS] Lean 4 workbench and Linux CLI for running proof agents and checking candidates against the original formal statements. A preset replay shows a failed candidate, its repair, and the final checks without a model API key.
- [AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha) — Open-source (MIT) Claude Code plugin for quantitative alpha research. A proposer agent builds factor candidates, and an adversarial reviewer reruns the evaluation and can veto them; 17 of 60 WorldQuant BRAIN submissions reached SPECTACULAR ([paper](https://arxiv.org/abs/2608.11250)).
- [Orkas](https://github.com/Orkas-AI/Orkas) — [OSS] MIT-licensed desktop workspace for macOS and Windows. Its DeepResearcher agent gathers source material and drafts auditable research reports with source references and flagged contradictions for manual review.
- [Researchzy](https://researchzy.com/) — Freemium research agent that works on its own cloud machine: it searches 250 million papers, reads the full texts, runs the statistics or meta-analysis, and drafts the write-up. AI Search screens papers against explicit criteria, and AI Survey turns them into a cited literature review.

---

## 🧪 End-to-End Research Systems

Hosted or packaged systems that connect a research direction to literature, experiments and a manuscript, rather than only a literature review.

- [AION](https://github.com/ztxtech/aion) — [OSS] MIT-licensed time-series research harness that checks forecast origins, sample overlap and leakage, runs experiments through Orca workers and requires independent review; install with Node.js 20+ via `npx @ztxtech/aion init` after setting up Magpie and Orca.
- [AutoResearch](https://autoresearch.me/en/) — Hosted end-to-end research system that starts from a research direction and connects literature exploration, testable ideas, model implementation, GPU experiments and manuscript drafting; private beta with administrator approval, 5,000 starter credits, and unpublished pricing. Distinct from karpathy/autoresearch.

---

## ⚖️ Tool Comparison Matrix

| Tool | Primary Use Case | Category | Open Source? | Self-Hostable? | Cost Model |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **NotebookLM** | PDF synthesis & grounded QA | Synthesis | ❌ | ❌ | Free |
| **Connected Papers** | Visual citation mapping | Graphs | ❌ | ❌ | Freemium |
| **Semantic Scholar** | Literature search & TLDRs | Search | ❌ | ❌ | Free |
| **SciSpace** | Math & table explanation | Reading | ❌ | ❌ | Freemium |
| **LaTeX-OCR** | Math equation digitization | Writing | ✅ | ✅ | Free / Open Source |
| **Mathpix Snip** | PDF to LaTeX extraction | Writing | ❌ | ❌ | Freemium |
| **Weights & Biases** | Experiment logging & metrics | MLOps | Freemium (Core) | ✅ (Local/Self-host) | Freemium |
| **MLflow** | Experiment tracking & models | MLOps | ✅ | ✅ | Free / Open Source |
| **Papers with Code** | SOTA benchmarks & paper repos | Reproducibility | ✅ | ❌ | Free |
| **MartLLM** | Pinned-model inference with quoted cost | MLOps | ❌ | ❌ | Paid |
| **STORM** | Automated deep literature reports | Autonomous | ✅ | ✅ | Free / Open Source |
| **ChemCrow** | Chemistry synthesis & planning | Autonomous | ✅ | ✅ | Free / Open Source |
| **Elicit** | Structured paper data extraction | Discovery | ❌ | ❌ | Freemium |

---

## 📚 Detailed Academic Guides

- [⚖️ Academic Integrity & AI Disclosure](docs/ACADEMIC_INTEGRITY.md) — Publisher policies and disclosure templates.
- [📝 Scientific Prompt Templates](docs/PROMPT_TEMPLATES.md) — Abstract writing, rebuttal drafts, and proofreading.
- [🔬 Computational Reproducibility Checklist](docs/REPRODUCIBILITY_CHECKLIST.md) — Best practices for code & data sharing.
- [📚 Reference Managers & Zotero Guide](docs/REFERENCE_MANAGERS.md) — Automated BibTeX pipelines.
- [🖋️ Publication-Grade LaTeX Guide](docs/LATEX_BEST_PRACTICES.md) — Formatting rules for camera-ready papers.

---

## 📖 BibTeX Citation

```bibtex
@misc{sajjadi2026awesomeresearch,
  title        = {Awesome AI Research Tools: A Curated Catalog of Literature Discovery, LaTeX, and Reproducibility Workflows},
  author       = {Sajjadi, Mahmoud},
  year         = {2026},
  howpublished = {\url{https://github.com/mahmoudsajjadi/awesome-ai-research-tools}}
}
```

### 📄 Selected Research & Foundational Publications

Authored and co-authored by [**Mahmoud Sajjadi**](https://scholar.google.com/citations?user=tkhCR5IAAAAJ&hl=en) in machine learning, foundation model evaluation, distributed AI, and federated learning:

0. **PACE: More Agents, More Samples, or More Thinking? Untangling Coordination, Ensembling, and Test-Time Compute in Multi-Agent LLMs**  
   *S. M. Sajjadi Mohammadabadi.*  
   *arXiv:2611.17610* (2026). [[Hugging Face Paper](https://huggingface.co/papers/2611.17610)] • [[GitHub Repo](https://github.com/mahmoudsajjadi/pace)] • [[PACE Studio (HF Space)](https://huggingface.co/spaces/sajjadi/pace-studio)] • [[Project Page](https://mahmoudsajjadi.github.io/pace/)]
   <p><img src="https://sajjadi-pace-studio.static.hf.space/assets/pace_workflow_loop.gif" width="680" alt="PACE 3-step evaluation workflow"></p>

1. **🔥 [NEWLY PUBLISHED] Sustainable Smart Grid Resilience and Renewable Integration Using Multi-Agent Reinforcement Learning**  
   *S. M. Sajjadi Mohammadabadi, S. M. Sajjadi.*  
   *Sustainability* (MDPI), Vol. 18, Issue 20, Article 10574 (2026). [[📄 **Read Open-Access on MDPI**](https://www.mdpi.com/2071-1050/18/20/10574)] • [[📥 **Download Official MDPI PDF**](https://www.mdpi.com/2071-1050/18/20/10574/pdf)] • [[DOI: 10.3390/su182010574](https://doi.org/10.3390/su182010574)] • [[Interactive Page & BibTeX](https://mahmoudsajjadi.github.io/papers/sustainable-smart-grid-resilience-marl.html)]

2. **A Survey of Large Language Models: Evolution, Architectures, Adaptation, Benchmarking, Applications, Challenges, and Societal Implications**  
   *S. M. Sajjadi Mohammadabadi, B. C. Kara, C. Eyupoglu, C. Uzay, M. S. Tosun, et al.*  
   *Electronics* 14 (18), 3580 (2025). [[Interactive Page & BibTeX](https://mahmoudsajjadi.github.io/papers/survey-large-language-models-evolution.html)] • [[DOI / Paper](https://doi.org/10.3390/electronics14183580)] • [[Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=tkhCR5IAAAAJ&citation_for_view=tkhCR5IAAAAJ:j3f4tGmQtD8C)]

3. **A Survey on Self-Supervised Learning: Recent Advances and Open Problems**  
   *J. Zhang, L. Yang, S. M. Sajjadi Mohammadabadi, F. Yan.*  
   *Neurocomputing*, 131409 (2025). [[Interactive Page & BibTeX](https://mahmoudsajjadi.github.io/papers/survey-self-supervised-learning-neurocomputing.html)] • [[DOI / Paper](https://doi.org/10.1016/j.neucom.2024.131409)] • [[Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=tkhCR5IAAAAJ&citation_for_view=tkhCR5IAAAAJ:e5wmG9Sq2KIC)]

4. **Speed Up Federated Learning in Heterogeneous Environments: A Dynamic Tiering Approach**  
   *S. M. Sajjadi Mohammadabadi, S. Zawad, F. Yan, L. Yang.*  
   *IEEE Internet of Things Journal* 12 (5), 5026-5035 (2024). [[Interactive Page & BibTeX](https://mahmoudsajjadi.github.io/papers/speed-up-federated-learning-dynamic-tiering.html)] • [[IEEE Xplore](https://doi.org/10.1109/JIOT.2024.3353457)] • [[Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=tkhCR5IAAAAJ&citation_for_view=tkhCR5IAAAAJ:mVmsd5A6BfQC)]

5. **Communication-Efficient Training Workload Balancing for Decentralized Multi-Agent Learning**  
   *S. M. Sajjadi Mohammadabadi, L. Yang, F. Yan, J. Zhang.*  
   *IEEE 44th International Conference on Distributed Computing Systems (ICDCS)* (2024). [[Interactive Page & BibTeX](https://mahmoudsajjadi.github.io/papers/decentralized-multi-agent-learning-icdcs.html)] • [[IEEE Xplore](https://doi.org/10.1109/ICDCS60910.2024.00032)] • [[Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=tkhCR5IAAAAJ&citation_for_view=tkhCR5IAAAAJ:ldfaerwXgEUC)]

6. **Generative Artificial Intelligence for Distributed Learning to Enhance Smart Grid Communication**  
   *S. M. Sajjadi Mohammadabadi, M. Entezami, A. K. Moghaddam, M. Orangian, et al.*  
   *International Journal of Intelligent Networks* 5, 267-274 (2024). [[Interactive Page & BibTeX](https://mahmoudsajjadi.github.io/papers/generative-ai-distributed-learning-smart-grid.html)] • [[DOI / Paper](https://doi.org/10.1016/j.ijin.2024.08.001)] • [[Google Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=tkhCR5IAAAAJ&citation_for_view=tkhCR5IAAAAJ:eQOLeE2rZwMC)]

7. **SOLAR: Communication-Efficient Model Adaptation via Subspace-Oriented Latent Adapter Reparametrization**  
   *S. M. Sajjadi Mohammadabadi, X. Ma, L. Yang, F. Yan, J. Zhang.*  
   *arXiv preprint arXiv:2604.08368* (2026). [[Interactive Page & Demo](https://mahmoudsajjadi.github.io/papers/solar-subspace-latent-adapter-peft.html)] • [[arXiv](https://arxiv.org/abs/2604.08368)] • [[Code](https://github.com/mahmoudsajjadi/solar-peft)]

8. **A Survey on Hallucination in Large Language Models: Definitions, Detection, and Mitigation**  
   *S. M. Sajjadi Mohammadabadi, B. C. Kara, C. Eyupoglu, O. Karakus.*  
   *arXiv preprint arXiv:2604.09912* (2026). [[Interactive Page & BibTeX](https://mahmoudsajjadi.github.io/papers/survey-hallucination-large-language-models.html)] • [[arXiv](https://arxiv.org/abs/2604.09912)]

> 🏛️ **Full Citation Archive**: Access all 21 peer-reviewed papers, Schema.org metadata, and 1-click citation widgets at the [**Mahmoud Sajjadi Academic Research Hub**](https://mahmoudsajjadi.github.io/research-hub.html).

---

## 🔗 Related Curations & Peer Directories

- **[Awesome AI Coding Tools (2026 Taxonomy & Benchmarks)](https://github.com/mahmoudsajjadi/awesome-ai-coding-tools)** — Sister catalog of autonomous coding agents, local foundation models, MCP servers, SWE-bench benchmarks, and an [Interactive GPU VRAM Calculator](https://mahmoudsajjadi.github.io/awesome-ai-coding-tools/).
- **[awesome-deep-learning-papers](https://github.com/terryum/awesome-deep-learning-papers)** — The most cited deep learning literature catalog, providing foundational readings for scientific AI.
- **[awesome-ai-for-science](https://github.com/ai4s-research/awesome-ai-for-science)** — Curated list of AI tools, libraries, and frameworks accelerating scientific discovery.
- **[Awesome-Scientific-Skills](https://github.com/InternScience/Awesome-Scientific-Skills)** — Open curated collection of agent skills for scientific research, academic writing, and bioinformatics.
- **[awesome-ai-tools](https://github.com/mahseema/awesome-ai-tools)** — Comprehensive directory of top AI tools across productivity, development, and research.
- **[awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing)** — Prompt templates and workflows for academic manuscript polishing.
- **[0x11c11e/awesome-ai-research-tools](https://github.com/0x11c11e/awesome-ai-research-tools)** — Peer index of research assistants and open scholarly APIs.
- **[Free LLM API Hub](https://github.com/pacocartones/free-llm-api-hub)** — [OSS] Free, MIT-licensed dataset of free LLM, embedding and speech API tiers; each provider entry is dated and links the provider's docs, so researchers can run experiments without a paid key and check a free tier's terms first.

---

## 🤝 Contributing

Contributions are welcome! Please check out [CONTRIBUTING.md](CONTRIBUTING.md) for submission criteria before opening a Pull Request.

---

## 📈 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=mahmoudsajjadi/awesome-ai-research-tools&type=Date)](https://star-history.com/#mahmoudsajjadi/awesome-ai-research-tools&Date)

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).
