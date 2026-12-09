# Vishnu Tallapareddy

**Senior Machine Learning Engineer** | Synthetic Data and Generative AI | Python, AWS SageMaker, MLOps

Columbus, OH | [Portfolio](https://vishnu14377.github.io/Vishnu-Portifolio/) | [LinkedIn](https://www.linkedin.com/in/vishnu-tallapareddy-860b63170)

I have built, trained, deployed and maintained production ML systems in Python since 2019, across healthcare (Johnson & Johnson), banking and fintech. For more than five years that work has run on AWS SageMaker: training jobs, pipelines, Feature Store, Model Registry, Model Monitor, and real-time and batch inference. My current focus is synthetic data: pipelines built on CTGAN, TVAE and Gaussian Copula (SDV) and on LLM-driven synthesis, producing privacy-safe stand-ins for PHI and PCI data.

## Focus areas

- **Synthetic data for regulated domains.** Tabular generators (CTGAN, TVAE, Gaussian Copula) and LLM-driven synthesis for PHI and PCI data, judged on fidelity, downstream utility and privacy.
- **Production ML on AWS.** SageMaker training jobs and pipelines, Feature Store, Model Registry, Model Monitor, and real-time and batch endpoints.
- **LLM evaluation and guardrails.** Golden-dataset evals, LLM-judge reliability, red-teaming, and validated LLM output before it reaches a database or a user.
- **Engineering practice.** Daily use of AI coding assistants, with changes going through pull-request review.

## Featured work

| Project | What it does | Stack |
| --- | --- | --- |
| [synthetic-claims-bench](https://github.com/vishnu14377/synthetic-claims-bench) | Benchmarks Gaussian Copula, CTGAN, TVAE and a from-scratch conditional diffusion model for synthetic healthcare claims on 30K patients, scored on fidelity, utility and a privacy gate. The diffusion model ranked first, keeping 73% of predictive lift. Includes a FastAPI/Docker service for SageMaker endpoints and SageMaker HPO and Model Registry job definitions. | Python, PyTorch, SDV, FastAPI, Docker, AWS SageMaker |
| [aiqa-platform](https://github.com/vishnu14377/aiqa-platform) | CLI quality gates for LLM applications: test generation from documents, golden-dataset evals, red-teaming (87 attack variants, mapped to the OWASP LLM Top 10) and shadow-traffic comparison. The LLM judge votes three times and can be calibrated against human labels. Runs in CI as a merge check. | Python, Anthropic SDK, OpenAI-compatible APIs, GitHub Actions |
| [arx-research](https://github.com/vishnu14377/arx-research) | Multi-agent LLM research loop over a knowledge graph built from local papers, notes and code. Cited graph nodes are checked deterministically, findings are scored by an independent temperature-0 LLM judge, and state is kept in SQLite with full-text search. | Python, NetworkX, SQLite (FTS5), Docker sandbox |
| [fileprocessor](https://github.com/vishnu14377/fileprocessor) | Local-first data workbench on DuckDB with natural-language-to-SQL. Generated SQL is validated at the syntax-tree level with sqlglot (single SELECT, table allowlist, function deny-list) and retried once with the error fed back. | FastAPI, DuckDB, sqlglot, litellm, React |

Other projects are listed under [repositories](https://github.com/vishnu14377?tab=repositories).

## Tech stack

| Area | Tools |
| --- | --- |
| Modeling and data | Python, PyTorch, scikit-learn, XGBoost, pandas, PySpark, SDV (CTGAN, TVAE, Gaussian Copula) |
| AWS | SageMaker, Bedrock, Lambda, Step Functions, Glue, EMR |
| Other cloud AI | Vertex AI, Azure OpenAI |
| LLM applications | LangGraph, MCP, FastAPI |
| MLOps and delivery | MLflow, Docker, GitHub Actions |
| Graph | Neo4j |

## Experience

| Period | Company | Role |
| --- | --- | --- |
| Jun 2025 - Present | Johnson & Johnson | AI/ML Engineer |
| Dec 2023 - Jun 2025 | Broadcom | AI/ML Engineer |
| Feb 2022 - Jun 2023 | Tata Consultancy Services | Data / ML Engineer, Banking and Fintech |
| May 2019 - Jan 2022 | Cognizant | Data Engineer |

## Education

- M.S. Computer Science, Franklin University, Columbus, OH (2023 - 2025)
- B.Tech. Computer Science and Engineering, Narsimha Reddy Engineering College, India

## Certifications

- AWS Certified Machine Learning - Specialty
- Neo4j Certified Professional
- Celonis EMS Technical Expert

## Contact

- Portfolio: [vishnu14377.github.io/Vishnu-Portifolio](https://vishnu14377.github.io/Vishnu-Portifolio/)
- LinkedIn: [vishnu-tallapareddy-860b63170](https://www.linkedin.com/in/vishnu-tallapareddy-860b63170)
