# 🤖 AI Lead Qualifier & Store Consultant (`lead-qualifier-assistant`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI/CLI previews of the commercial `lead-qualifier-assistant` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A **knowledge-base-grounded AI lead qualification assistant and store consultant** written in Python (`3.10+`). It combines a resumable 4-step questionnaire state machine (`LeadQualifierEngine`), strict anti-hallucination article retrieval (`KnowledgeBaseRetriever`), configurable inactivity reminders, automatic human manager hand-off with executive briefs (`bot_paused_for_manager`), a pluggable LLM adapter (`OpenAICompatibleAdapter` + zero-key offline `GroundedMockLLMAdapter`), a CLI runner, and a 3-tab **Streamlit consultant widget & manager console**.

---

## 🎯 Who It Is For

Built for **e-commerce stores, B2B wholesale suppliers, service agencies, and online platforms** that need a reliable front-line consultant in a web chat widget or messaging channel to:
1. Answer free-form prospect questions **strictly from verified Knowledge Base articles** (wholesale pricing tiers, MOQ, shipping cutoffs, warranty terms, partner onboarding) without inventing policies.
2. Guide prospects through a structured **4-step qualification questionnaire** (`business_type`, `monthly_volume`, `timeline`, `contact_info`) while preserving progress across pauses and allowing mid-flow questions or answer edits (`update timeline: This week`).
3. Dispatch **scheduled inactivity reminders** (`send_due_reminders`) honoring `REMINDER_INTERVAL_MINUTES` and `MAX_REMINDERS` with instant opt-out (`stop` / `unsubscribe`).
4. Hand off qualified leads—or prospects who request a human—to a **live account manager** with the full transcript, collected fields, and an executive **Manager Hand-off Brief** while pausing automated bot replies.

---

## ✨ Key Features

- **Grounded Knowledge Base Retrieval (`knowledge_base.py` — `KnowledgeBaseRetriever`)**:
  - Scores `KnowledgeArticle` entries via keyword matching (`+2.5`), title token overlap (`+1.5`), and body token overlap (`+0.5`) with a `1.5` minimum confidence floor.
  - Ships with 4 default B2B/store policy articles (`kb_wholesale_terms`, `kb_shipping_delivery`, `kb_returns_warranty`, `kb_registration_process`). If a query scores below `1.5`, the assistant explicitly flags the question for a human manager instead of guessing.
- **Resumable 4-Step Questionnaire State Machine (`engine.py` — `LeadQualifierEngine`)**:
  - Classifies incoming messages via `detect_user_intent()` into 5 `UserIntent` types (`OPT_OUT`, `REQUEST_MANAGER`, `UPDATE_ANSWER`, `QUESTION`, `ANSWER`) and persists every `LeadSession` (`in_progress`, `qualified`, `handed_off`, `opted_out`) and `ChatMessage` turn in SQLite (`LeadStorage`: `lead_sessions` and `kb_articles` tables).
  - Answers mid-flow KB questions with `cited_article_id` provenance and immediately re-prompts the active questionnaire step without losing prior answers.
  - Validates step input lengths (`min_length` + `validation_hint`), supports `change <field>: <value>` / `update <field>: <value>` edits, and lets managers return control to the bot via `resume_bot_automation()`.
- **Time-Windowed Inactivity Reminders (`send_due_reminders`)**:
  - Checks elapsed idle time against `REMINDER_INTERVAL_MINUTES` (`default: 30`), caps follow-ups at `MAX_REMINDERS` (`default: 2`), and skips sessions that are `qualified`, `handed_off`, `opted_out`, or paused for a manager.
- **Pluggable Offline & OpenAI LLM Adapters (`llm_adapter.py`)**:
  - Runs 100% offline out of the box with `GroundedMockLLMAdapter`; when `OPENAI_API_KEY` is configured, `OpenAICompatibleAdapter` calls OpenAI Chat Completions (`temperature=0.0`) strictly constrained to the retrieved `KnowledgeArticle` and falls back automatically to `GroundedMockLLMAdapter` on network or API errors.
- **3-Tab Interactive Streamlit Console (`dashboard.py`) & CLI (`cli.py`)**:
  - **Tab 1**: Interactive AI Consultant chat widget paired with a live session state & hand-off brief inspector.
  - **Tab 2**: Manager Hand-off Queue table across all sessions with transcript & JSON field drill-down.
  - **Tab 3**: Live Knowledge Base Editor to inspect, add, or update `kb_articles` in SQLite without restarting.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Channels["Visitor & Manager Surfaces"]
        WID["Streamlit Chat Widget\n(Tab 1: Customer View)"]
        MGR["Streamlit Manager Queue\n& KB Editor (Tabs 2 & 3)"]
        CLI["CLI Scenario Runner &\nInteractive Terminal Chat"]
    end

    subgraph Core["Lead Qualifier Engine (src/lead_qualifier_assistant)"]
        INT["detect_user_intent()\n(QUESTION / ANSWER / UPDATE_ANSWER /\nREQUEST_MANAGER / OPT_OUT)"]
        ENG["LeadQualifierEngine\n(4-Step Resumable State Machine)"]
        RET["KnowledgeBaseRetriever\n(Keyword + Token-Overlap Scoring)"]
        REM["send_due_reminders()\n(Interval + Max Cap)"]
    end

    subgraph Adapters["Persistence & LLM Adapters"]
        DB[("SQLite LeadStorage\n(lead_sessions + kb_articles)")]
        LLM["LLMAdapter\n(GroundedMockLLMAdapter /\nOpenAICompatibleAdapter)"]
    end

    WID --> INT
    CLI --> INT
    INT --> ENG
    ENG --> RET
    RET --> LLM
    ENG --> DB
    REM --> DB
    DB <--> MGR
```

---

## 🔄 Qualification & Hand-Off Data Flow

```mermaid
sequenceDiagram
    participant U as Prospect / Visitor
    participant E as LeadQualifierEngine
    participant KB as KnowledgeBaseRetriever
    participant LLM as LLMAdapter
    participant DB as LeadStorage (SQLite)

    U->>E: start_or_resume_session() -> Step 1 (business_type)
    U->>E: "Online electronics & accessories boutique"
    E->>DB: Save business_type, advance to Step 2 (monthly_volume)
    U->>E: "Wait, what are your wholesale discount tiers?" (Mid-flow QUESTION)
    E->>KB: retrieve(query) -> kb_wholesale_terms
    KB-->>LLM: Grounded KnowledgeArticle
    LLM-->>U: Cited KB answer + re-prompt Step 2
    U->>E: Complete Steps 2..4 (or send REQUEST_MANAGER trigger)
    E->>LLM: summarize_for_manager(session)
    E->>DB: Save status=QUALIFIED/HANDED_OFF, bot_paused_for_manager=True, handoff_summary
```

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs `src/` package so `python -m lead_qualifier_assistant.cli` is importable
cp .env.example .env
```

### 2. Run Multi-Scenario Verification or Interactive Terminal Chat in CLI

```bash
# Automated walkthrough of: (1) Full qualification + mid-flow KB QA + answer edit,
# (2) Inactivity reminder dispatch, and (3) Immediate manager hand-off:
python -m lead_qualifier_assistant.cli --simulate-scenarios

# Or launch an interactive terminal chat session (resumable by --session-id):
python -m lead_qualifier_assistant.cli --chat --session-id cli-visitor-01
```

### 3. Launch the Interactive Streamlit Chat Widget & Manager Console

```bash
streamlit run src/lead_qualifier_assistant/dashboard.py
```

---

## ⚙️ Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | `""` _(empty)_ | Optional OpenAI API key. Uses deterministic offline `GroundedMockLLMAdapter` when empty. |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI Chat Completions model used when `OPENAI_API_KEY` is set. |
| `ASSISTANT_DB_PATH` | `data/lead_assistant.db` | SQLite database file path for `lead_sessions` and `kb_articles`. |
| `MAX_REMINDERS` | `2` | Maximum number of inactivity follow-up reminders sent per incomplete session. |
| `REMINDER_INTERVAL_MINUTES` | `30` | Minutes of idle time required before an `in_progress` session is eligible for a reminder. |

---

## 🖥 Sample CLI Output

```text
$ python -m lead_qualifier_assistant.cli --simulate-scenarios
=== Scenario 1: Full Qualification + Mid-Flow Grounded KB Question ===
[Sophia]: Online electronics & accessories boutique
[Assistant]: Got it! 👍

**Question (2/4)**: What is your estimated monthly order volume or budget tier (e.g., Starter <$1k, Growth $1k-$5k, Enterprise $5k+)?

[Sophia]: Wait, what are your wholesale discount tiers and minimum order?
[Assistant]: 📚 **Wholesale & Partner Pricing Tiers**: Our partner program has 3 tiers: Starter (MOQ $500/month, 15% discount), Growth ($1,500+/month, 25% discount + net-14 terms), and Enterprise ($5,000+/month, 35% discount + dedicated account manager).

---
Let's continue your qualification:
**Question (2/4)**: What is your estimated monthly order volume or budget tier (e.g., Starter <$1k, Growth $1k-$5k, Enterprise $5k+)?

--- Generated Manager Hand-off Summary ---
📋 **Manager Hand-off Brief — Session `demo-lead-qualified`**
- **Lead Name**: Sophia Carter
- **Stage**: `QUALIFIED` (4/4 qualification fields collected)
- **Collected Qualification Data**:
- **business_type**: Online electronics & accessories boutique
- **monthly_volume**: Growth tier ($2,500/month)
- **timeline**: This week
- **contact_info**: sophia.carter@boutique-demo.example.com
- **Recent Customer Questions**: Wait, what are your wholesale discount tiers and minimum order?
```

---

## 🧪 Running Tests & Linter

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Custom Integrations

- **Local Lexical KB Scoring**: `KnowledgeBaseRetriever` uses fast deterministic keyword and token-overlap scoring in SQLite with zero vector-DB dependencies; hybrid vector retrieval can be plugged in for multi-thousand-document catalogs.
- **OpenAI Endpoint & Outbound Channel Connectors**: `OpenAICompatibleAdapter` targets `https://api.openai.com/v1/chat/completions` (`summarize_for_manager` uses the deterministic structured brief template), and sessions are managed in Streamlit/SQLite; Telegram Bot (`aiogram 3`), website embed widgets, custom LLM base URLs, and CRM webhook dispatchers (HubSpot, Pipedrive, KeyCRM, SendPulse) are delivered during turnkey deployment.

---

## 🖼️ User Interface & System Preview

*Captured directly from the Streamlit consultant widget, manager hand-off console, CLI runner, and pytest suite.*

![Streamlit consultant widget mid-conversation answering a wholesale KB question and advancing to step 2/4](screenshots/02_dash1_chat_midway.png)

![Streamlit consultant widget upon completing 4/4 qualification fields with generated Manager Hand-off Brief](screenshots/02_dash1_chat_qualified_handoff.png)

![Automated test suite output: 8 pytest checks passing](screenshots/01_tests.png)

All screenshots (7): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
