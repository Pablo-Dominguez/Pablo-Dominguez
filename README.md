# Pablo Domínguez Balbás

**AI & data engineer with a mathematician's background.** Granada, Spain.

[Website](https://pablo.pablos-streaming.duckdns.org) ·
[About](https://pablo.pablos-streaming.duckdns.org/about) ·
[LinkedIn](https://www.linkedin.com/in/pab-dom-bal/) ·
[Contact](https://pablo.pablos-streaming.duckdns.org/contact) ·
[FSM on Hackage](https://hackage.haskell.org/package/FSM)

I build the part of an AI system that keeps working after the demo: pipelines on Azure
(Databricks, Snowflake, PySpark), LLM features with evaluation in front of them, and — because
I trained as a mathematician — optimisation models that someone else can read and argue with.
Six years of it, across retail, telecoms and consulting.

What is public in this account is mostly research code. I would rather publish the reasoning
than a screenshot of a notebook, including the parts that turned out to be wrong: `GenTT`
documents a model that is infeasible on the real instance, and says so on its first screen.

---

## Public repositories

| Repository | What it is | Stack |
| --- | --- | --- |
| **[farms-logistics](https://github.com/Pablo-Dominguez/farms-logistics)** | Farm-to-biomethane supply-chain design. One mixed-integer program decides where drying and biomethane plants open and how slurry, dried product, methane and fertiliser travel through the network. An open-solver re-release of my doctoral research code — HiGHS/CBC instead of Gurobi, reproducible instances, a benchmark CLI and three executed notebooks. | `Python` `PuLP` |
| **[GenTT](https://github.com/Pablo-Dominguez/GenTT)** | University course timetabling on the ITC2019 instances: parser and ETL, a MILP baseline (1,239 classes, 4.6·10⁸ binaries) together with the analysis of why it fails, and the full design of the genetic algorithm meant to replace it — pseudocode plus a typed code draft. | `Python` `Jupyter` |
| **[my-stack-fsm-package](https://github.com/Pablo-Dominguez/my-stack-fsm-package)** | CTL model checking over finite state machines — the practical part of a dissertation on model checking. States and inputs as a transition matrix, atomic propositions as labels, formulas answered for every state at once by the classical backward fixpoint. Published on [Hackage](https://hackage.haskell.org/package/FSM) as `FSM`. | `Haskell` |
| **[homelab](https://github.com/Pablo-Dominguez/homelab)** | The self-hosted stack this website runs on: a single Linux host, two dozen containerised services behind one Traefik edge, CrowdSec in front, AdGuard DNS for the house, a VPN, and a Beancount/Fava ledger for the money. | `Docker` `Shell` |

[![CI](https://github.com/Pablo-Dominguez/GenTT/actions/workflows/ci.yml/badge.svg)](https://github.com/Pablo-Dominguez/GenTT/actions/workflows/ci.yml)
[![CI](https://github.com/Pablo-Dominguez/farms-logistics/actions/workflows/ci.yml/badge.svg)](https://github.com/Pablo-Dominguez/farms-logistics/actions/workflows/ci.yml)
[![Haskell CI](https://github.com/Pablo-Dominguez/my-stack-fsm-package/actions/workflows/haskell.yml/badge.svg)](https://github.com/Pablo-Dominguez/my-stack-fsm-package/actions/workflows/haskell.yml)
[![Hackage](https://img.shields.io/hackage/v/FSM.svg)](https://hackage.haskell.org/package/FSM)

## Research

**Agricultural logistics (doctoral work).** A mixed-integer program for the strategic design of
a farm-to-biomethane supply chain: where to open drying and biomethane plants, how to route
four commodity layers, and what the cost curve does when fixed costs sweep across the range of
interest — instances built from the Spanish livestock census. The code is released so that the
experiments can be re-run by anyone with an open solver; the `thesis` branch keeps the original
artefacts as they were.

**Timetabling (ITC2019).** The university course timetabling problem, formalised and parsed
from the competition's XML, then modelled exactly — and the model is the interesting part
precisely because it does not work: its objective is degenerate on the feasible region, its
trimming rule makes the instance infeasible, and the formulation reaches hundreds of millions
of binaries. `GenTT` records that dead end, states the limitation, and specifies the genetic
algorithm designed to go around it.

**Model checking.** CTL over finite state machines in Haskell, from the automaton layer
through the labelling layer to the fixpoint algorithm (`EX`, `EU` and `AU` solved by walking
predecessors, the rest reduced to those). It started as coursework, became a dissertation, and
is now a package anyone can `cabal install`.

There are no journal papers to point at yet — the research output so far is software,
documented closely enough to be read like one.

## Selected roles

| Years | Role |
| --- | --- |
| 2025 — now | **Senior Data & AI Engineer, Capgemini** — design, delivery and operation of AI solutions for a major retail client on Databricks, Snowflake and MLflow; mentoring, and pipelines that have to survive an audit rather than a demo. |
| 2024 — 2025 | **Senior GenAI Engineer, Inetum** — an NLP-driven SQL agent framework: ReAct-style orchestration over seven kinds of tool call, evaluated with Ragas, traced with LangSmith and Arize Phoenix, and gated by enterprise rules before anything touched data. |
| 2023 — 2024 | **AI & DevOps Engineer, Telefónica** — retrieval-augmented answers over internal sources that had never been indexed together, shipped inside Microsoft Teams. |
| 2019 — 2020 | **Data Scientist, KPMG** — computer vision for road infrastructure (OpenCV, TensorFlow) and demand forecasting for a fuel retailer (PySpark, XGBoost on Databricks). |
| 2019 | **Data Science Intern, IBM** — data preparation and model evaluation, the year I learned that most of the work happens upstream of the model. |

Mathematics in Seville and Granada, where Haskell was the language of the syllabus and where I
picked up the habit of writing the proof before the program. MSc in Advanced Mathematics
afterwards.

## Toolbox

`Python` · `Spark / PySpark` · `SQL` · `Airflow` · `Snowflake` · `Databricks` · `MLflow` ·
`LangChain / LangGraph` · `Ollama` · `FastAPI` · `Docker` · `Traefik` · `Linux` ·
`PuLP / HiGHS` · `Haskell` · `R` — and enough mathematics to notice when a number is measuring
the wrong thing.

---

Open to senior AI & data engineering roles, and to conversations about a platform that is not
behaving — [the contact page](https://pablo.pablos-streaming.duckdns.org/contact) is the
fastest route. The longer version of all of this, with write-ups, is on
[pablo.pablos-streaming.duckdns.org](https://pablo.pablos-streaming.duckdns.org).

