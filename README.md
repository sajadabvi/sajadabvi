# Sajad Abavisani

Causal AI Researcher · Ph.D. in Electrical and Computer Engineering, Georgia Institute of Technology (2026)

I develop methods for recovering causal structure from time series that are noisy and sampled more slowly than the processes that generate them, and I apply them to brain imaging, including fMRI from 311 people with and without schizophrenia. This work has led to papers at NeurIPS 2026 and ICLR 2023 (oral). I also build LLM agents that run on my own server, including a daily portfolio-research pipeline.

I am looking for Research Scientist, Applied Scientist, and Quantitative Researcher roles. U.S. permanent resident; no visa sponsorship required.

[Website](https://sajadabvi.github.io) · [Google Scholar](https://scholar.google.com/citations?user=tuDtPWgAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/sajadabavisani) · [Resume](https://sajadabvi.github.io/resume/) · s.abavisani@gatech.edu

## Research

| Work | Summary | Status | Links |
| --- | --- | --- | --- |
| **RnR** | Answer set programming meta-solver that refines the output of any causal discovery algorithm (PCMCI, FASK, MVGC, GIMME), raising edge F1 by 45% over those methods. | NeurIPS 2026 | [Code](https://github.com/sajadabvi/gunfolds) |
| **Directional brain networks under temporal undersampling** | Application of RnR to resting-state fMRI from 311 people with and without schizophrenia. | Under review, *Network Neuroscience* | [Preprint](https://doi.org/10.64898/2026.08.09.743708) |
| **GRACE-C** | Rate-agnostic causal estimation via constraints; reduces a benchmark from 17 hours to 6 seconds. | ICLR 2023, oral (notable top 25%) | [Paper](https://openreview.net/forum?id=B_pCIsX8KL_) |
| **ION-C** | Integrates causal models learned from separate, partially overlapping datasets into one model. | Under review, ICLR 2027 | [arXiv](https://arxiv.org/abs/2411.04243) |
| **Brain-as-Language** | Discrete tokenization of brain signals that is closed under slower sampling, with a time × region transformer trained on about one million simulated recordings; scores directed links at 0.71–0.77 AUROC. | In preparation | [Code](https://github.com/sajadabvi/fmri_tokens_causal) |
| **Solution-Set Transformer** | Graph and Set Transformer that learns diagnostic biomarkers from the multi-graph output of RASL to classify healthy and schizophrenia subjects. | Research code | [Code](https://github.com/sajadabvi/gunfolds/blob/master/gunfolds/scripts/analysis/solution_set_transformer.py) |
| **LLM-guided causal graph selection** | Mistral-7B fine-tuned with LoRA/QLoRA to select the ground-truth graph from a RASL equivalence class using chain-of-thought reasoning. | Research code | [Code](https://github.com/sajadabvi/llm-causal-select) |

## Engineering projects

| Project | Summary |
| --- | --- |
| [Morning Brief](https://github.com/sajadabvi/morning-brief) | Daily research on a live portfolio, run on a home server. Two local models (Gemma 4 for triage, Qwen3.5-122B for the verdict) keep only signals they agree on, and the result is emailed at 8 AM. |
| [Local LLM Council](https://github.com/sajadabvi/local-llm-council) | Hybrid LLM council served as an OpenAI-compatible FastAPI endpoint: two local models answer independently and anonymously rank each other's responses, then a GPT-5.5 chairman synthesizes the final answer. |
| [Local LLM Monitor](https://github.com/sajadabvi/local-llm-monitor) | Native macOS dashboard for on-device models: memory footprint, system pressure, and token timing recorded by a proxy that never reads prompts. |
| [Quantfolio](https://github.com/sajadabvi/quantfolio) | Portfolio signal engine that scores news on materiality, portfolio impact, novelty, and urgency, and routes it to a morning brief, an hourly digest, or a push alert. |

## Writing

Lecture notes, each with an accompanying video:

- [Why Cross-Entropy? A Geometric Tour of Loss Functions](https://sajadabvi.github.io/blog/why-cross-entropy/)
- [Why L1 Gives Zeros: The Geometry of L1 and L2 Regularization](https://sajadabvi.github.io/blog/why-l1-gives-zeros/)

## Technical skills

- **Languages:** Python, C++, Java, R, SQL, Bash
- **Machine learning:** PyTorch, TensorFlow, scikit-learn, Hugging Face Transformers and PEFT (LoRA/QLoRA)
- **Causal inference and time series:** causal discovery, Granger causality, VAR, PCMCI
- **Optimization:** answer set programming (clingo), combinatorial and graph algorithms
- **LLM systems:** retrieval-augmented generation, multi-agent pipelines, evaluation harnesses, Ollama, FastAPI
- **Infrastructure:** Linux, SLURM clusters (A100/H100), Docker, GitHub Actions, pytest
