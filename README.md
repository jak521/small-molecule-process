# Pharmaceutical Manufacturing Multi-Agent System

A capstone project modeling a small molecule pharmaceutical tablet manufacturing process using a multi-agent system built on [LangGraph](https://github.com/langchain-ai/langgraph). Each unit operation in the manufacturing process is represented as an autonomous agent that validates its own inputs, performs process calculations, and passes outputs downstream to the next agent.

## Process Overview

The simulated manufacturing pipeline consists of four sequential unit operations:

1. **API & Excipient Blend** — Blends the active pharmaceutical ingredient (API) with excipients. Outputs blend uniformity, temperature, total composition, and flowability.
2. **Lubricant Blend** — Blends lubricant into the mixture. Outputs blend uniformity, temperature, total composition, and flowability.
3. **Compression** — Compresses the blend into tablets. Outputs potency uniformity, tablet temperature, and hardness.
4. **Film Coating** — Applies a film coat to the tablets. Outputs color uniformity and tablet temperature.

### Critical Quality Attributes (CQAs)

The system tracks the following tablet-level quality attributes across the process:

| CQA | Description |
|---|---|
| Potency | mg of API per tablet |
| Content Uniformity | Standard deviation of potency across tablets |
| Degradates | Temperature-dependent degradation products |
| Disintegration | Time for tablet to break down (must fall within acceptable range) |
| Color | Must be uniform across the batch |

---

## Project Structure

```
small-molecule-process/
├── .venv
├── agents/
│   ├── api_blend.py                # Agent 1: API & excipient blending
│   ├── lubricant_blend.py          # Agent 2: Lubricant blending
│   ├── compression.py              # Agent 3: Tablet compression
│   └── film_coating.py             # Agent 4: Film coating
├── state/
│   └── classes.py                  # Helper classes for state variables
│   └── graph_state.py              # Shared graph state
│   └── local_states.py             # Local agent states
├── tools/
│   ├── api_blend_calcs.py          # Dummy calculation functions for agent 1
│   ├── lubricant_blend_calcs.py
│   ├── compression_calcs.py
│   └── film_coating_calcs.py
├── .env.example                    # Environment variable template
├── .gitignore
├── main.py                         # LangGraph graph definition and compilation
├── pyproject.toml                  # Project dependencies (managed by uv)
└── README.md
```

---

## Branching Strategy

> **Important:** Never commit directly to `main` or `dev`. All development work should happen on feature branches.

### Branch Structure

```
main        ← stable, production-ready code only
└── dev     ← integration branch; all feature branches merge here
    ├── feature/api-blend-agent
    ├── feature/compression-agent
    └── feature/graph-pipeline
```

### Workflow

```bash
# 1. Always start from an up-to-date dev branch
git checkout dev
git pull origin dev

# 2. Create your feature branch off dev
git checkout -b feature/your-feature-name

# 3. Do your work, commit often
git add .
git commit -m "feat: add blend uniformity calculation"

# 4. Push your branch and open a pull request into dev
git push origin feature/your-feature-name
# Then open a PR on GitHub: feature/your-feature-name → dev
```

PRs into `main` should only come from `dev` and require team review. Direct pushes to `main` are not permitted.

### Branch Naming Conventions

| Prefix      | Use for |
|-------------|---|
| `feature/`  | New functionality |
| `debug/`    | Bug fixes |
| `refactor/` | Code restructuring without behavior change |
| `docs/`     | Documentation updates only |

---

## Environment Setup

### Prerequisites

- [uv](https://docs.astral.sh/uv/) — Python package and project manager
- Python 3.11+
- Groq API key

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/jak521/small-molecule-process.git
cd small-molecule-process

# 2. Install dependencies (uv creates the virtual environment automatically)
uv sync

# 3. Copy the environment template and fill in your values
cp .env.example .env
```

### Running the Graph

```bash
uv run python main.py
```

### Running Tests

```bash
uv run pytest
```

### Linting

```bash
uv run ruff check .
```

---

## Environment Variables

Copy `.env.example` to `.env` and populate the values. **Never commit your `.env` file.**

### `.env.example`

```env
# -------------------------------------------------------
# Groq
# -------------------------------------------------------
GROQ_API_KEY=your-groq-api-key-here

# -------------------------------------------------------
# LangGraph / LangSmith (optional but recommended for tracing)
# -------------------------------------------------------
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
LANGCHAIN_API_KEY=your-langsmith-api-key-here
LANGCHAIN_PROJECT=small-molecule-process
```

---

## Human-in-the-Loop

Each agent validates its own required inputs at runtime. If any inputs are missing, the agent will pause graph execution using LangGraph's `interrupt()` mechanism and prompt the user in the terminal to supply the missing values before continuing. This design keeps validation logic self-contained within each agent, making it easy to add, remove, or swap agents without changing any upstream orchestration logic.

---

## Dependencies

Managed via `pyproject.toml` using `uv`.

| Package          | Purpose                                |
|------------------|----------------------------------------|
| `langgraph`      | Multi-agent graph orchestration        |
| `langchain-groq` | Groq LLM integration                   |
| `langchain-core` | LangChain base abstractions            |
| `python-dotenv`  | Load environment variables from `.env` |
| `pytest` *(dev)* | Unit testing                           |
| `ruff` *(dev)*   | Linting and formatting                 |

