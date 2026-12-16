# Zoubair Entifi

Software and AI Engineer trained at **1337 Coding School (UM6P / 42 Network)** and pursuing a Licence in Artificial Intelligence and Software Engineering at **FPO (Université Ibn Zohr)**. I build grounded RAG pipelines, streaming LLM backends in Python/FastAPI/PostgreSQL, and low-level networked systems in C and C++.

[Portfolio](https://zombieb0y.github.io/) · [LinkedIn](https://www.linkedin.com/in/zoubair-entifi/) · [zou.entifi@gmail.com](mailto:zou.entifi@gmail.com)

---

## Featured Projects

| Project | Problem Solved | Stack | Key Engineering Detail |
| :--- | :--- | :--- | :--- |
| [**1337-nexus**](https://github.com/AnasBenba/1337-nexus) | Cross-campus project collaboration with grounded 42 curriculum Q&A and structured pitch critiques | Python, FastAPI, PostgreSQL 17, pgvector, Gemini 2.5 Flash, React, TypeScript | Built PDF/Markdown RAG ingestion, SSE citation streaming, and a brokerless `FOR UPDATE SKIP LOCKED` async worker (`#1` contributor) |
| [**Asteroid-Impact-Simulator**](https://github.com/zombieB0Y/Asteroid-Impact-Simulator) | Translates raw NASA NeoWs orbital telemetry into interactive 3D simulations and impact risk reports | Python, Flask, Three.js, Leaflet, NASA NeoWs API, Gemini 2.5 Flash | Server-side kinetic energy modeling (megatons TNT) + Gemini REST prompt pipeline with `/config` key isolation |
| [**FT_IRC**](https://github.com/zombieB0Y/FT_IRC) | Handles concurrent TCP IRC clients and partial packets without threads or networking libraries | C++98, POSIX sockets, Linux `epoll`, Make | Single-threaded non-blocking `epoll` event loop with per-client I/O buffering and full channel operator modes (`i/t/k/o/l`) |
| [**Inception**](https://github.com/zombieB0Y/Inception) | Reproducible, isolated HTTPS web stack built without prebuilt application container images | Docker, Docker Compose, Debian, Nginx (TLSv1.3), WordPress PHP-FPM, MariaDB, cAdvisor | Custom `debian:bookworm` Dockerfiles, idempotent first-boot init scripts, bind-mounted volumes, and live cAdvisor telemetry |
| [**minishell**](https://github.com/zombieB0Y/minishell) | Interactive POSIX-inspired command-line interpreter under strict C memory and process rules | C, POSIX syscalls, GNU Readline, Make | Custom lexer, quote/env expander, grammar parser, heredocs, pipe/redirection executor, and scoped allocation tracker |
| [**DealFinder-AI**](https://github.com/zombieB0Y/DealFinder-AI) | Automates filtering and price-drop tracking across noisy bilingual Moroccan laptop listings | Python 3.11+, `httpx`, SQLite, Discord Webhooks | Deterministic FR/EN/AR regex spec parser, upgrade-cost budget scoring, and SQLite price-drop deduplication |

---

## Tech Stack

- **Languages:** Python, C, C++ (C++98), TypeScript, JavaScript, SQL, Bash
- **Systems & Backend:** FastAPI, Flask, SQLAlchemy (async), Alembic, PostgreSQL 17, MariaDB, SQLite, POSIX sockets, Linux `epoll`, `pthreads`, REST & SSE
- **AI & Data:** RAG pipelines, `pgvector`, Gemini 2.5 Flash, `gemini-embedding-001`, LangChain text splitters, `tiktoken`, prompt-injection defenses
- **Infra & Tooling:** Docker, Docker Compose, Nginx (TLSv1.3), cAdvisor, Linux (Debian/Ubuntu), GitHub Actions CI, `pytest`, `mypy`, `ruff`, Playwright, Astro
