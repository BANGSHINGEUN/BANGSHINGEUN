# Shingeun Bang

**PhD student in Data Science — Seoul National University, [Oh Research Group](https://minoh.io)**

Diversity-preserving RL & RL-guided generative models: **GFlowNets**, **diffusion / flow matching**, and **LLM / recommender systems**.

Currently: *GFlowNet exploration & adaptive termination* (manuscript under review).

---

## Featured projects

### [2026_diffusion_project](https://github.com/BANGSHINGEUN/2026_diffusion_project) — How CFG steers samples
An interactive essay and 2D simulator on how classifier-free guidance steers diffusion samples, and why
pushing samples closer to a condition shrinks their diversity. Two fractal trees are modelled as a Gaussian
mixture; the sampler integrates the guided score for 1,200 fixed starting particles at the noise level and
guidance strength you choose, and reports fidelity and effective-area diversity for every setting.
Python for the simulation, a browser-side visualization, deployed on GitHub Pages.
**[Live demo →](https://bangshingeun.github.io/2026_diffusion_project/)**

### [SAPIENT](https://github.com/BANGSHINGEUN/SAPIENT) — a leak-free LLM user simulator for conversational recommendation
Built on **SAPIENT** (Du, Peng & Ning, *Mastering Multi-turn Conversational Recommendation with Strategic
Planning and Monte Carlo Tree Search*, [arXiv:2410.09580](https://arxiv.org/abs/2410.09580); original code:
[ninglab/SAPIENT](https://github.com/ninglab/SAPIENT)). I replaced the paper's deterministic oracle with an
LLM user simulator that never sees the target item or its ground-truth attributes — persona cards rendered
from the interaction history, plus accept / reject / uncertain decisions at a strictness-derived threshold —
and trained and evaluated DQN + MCTS agents in that environment. The repository keeps the original paper's
code and datasets for reference; my additions live in `persona/`, `verify_persona/`, `train_persona.py` and
`evaluate_persona*.py`.

### [GoogleScholarCitationOrder](https://github.com/BANGSHINGEUN/GoogleScholarCitationOrder) — Google Scholar results ranked by citations
Google Scholar does not sort search results by citation count, so this does: Selenium scraping with
pagination, year and minimum-citation filters, and JSON/CSV export, exposed both as a CLI
(`scholar_search.sh`) and as a FastAPI service over SQLAlchemy storage. Containerized with Docker Compose,
with a pytest suite.

### [continuousGFN-MaxEntDP](https://github.com/BANGSHINGEUN/continuousGFN-MaxEntDP) — continuous GFlowNets on a synthetic task
Experiments on the synthetic continuous task from the Continuous GFlowNets paper: trajectory-balance and
max-entropy objectives, tied forward/backward policy parameterization, component and schedule sweeps, and
optional Weights & Biases logging.

## Collaborations & team projects

- **[0HOON/Team8-AVOCO](https://github.com/0HOON/Team8-AVOCO)** — *AVOCO*, a Streamlit meta-review helper: it
  gathers a paper's reviews from the OpenReview API, indexes them in FAISS through LangChain, and drafts
  review, inconsistency, discussion and meta-review summaries. I contributed the meta-review generator and
  the OpenAI text-embedding pipeline.
- **[dxyxn0810/SillokChatbot](https://github.com/dxyxn0810/SillokChatbot)** — a first-person interview chatbot
  of King Danjong, answering from a FAISS index of the *Veritable Records of the Joseon Dynasty*
  (조선왕조실록) with a chain-of-thought retrieval planner. I built its evaluation framework: dataset builder,
  baseline runner, Recall@k-style retrieval metrics and rubric-based LLM-judge scoring, and the five-baseline
  comparison report.
- **[SeHoPyo/Rec-R1](https://github.com/SeHoPyo/Rec-R1)** — Rec-R1, bridging generative LLMs and user-centric
  recommendation systems through reinforcement learning; repository collaborator.
- **Boostcamp AI Tech 6, NLP track** — [level2-klue-nlp-05](https://github.com/BANGSHINGEUN/level2-klue-nlp-05)
  (KLUE team competition).
