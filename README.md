# 🔬 AT&S AI Enablement Assistant — PoC

> A Python AI agent that answers PCB/IC substrate manufacturing questions  
> and explains AI concepts to non-technical staff — built as a Digital & AI Enablement proof of concept.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Anthropic](https://img.shields.io/badge/Powered%20by-Claude%20AI-orange?style=flat-square)
![Gradio](https://img.shields.io/badge/UI-Gradio-ff6b6b?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-PoC%20Complete-brightgreen?style=flat-square)

---

## 📌 Overview

This project is a **small AI proof-of-concept (PoC)** — the core deliverable of the  
AT&S Digital & AI Enablement role — demonstrating how conversational AI can:

- Help **engineers** query PCB/IC substrate knowledge instantly
- Help **non-technical staff** understand AI and digital tools in plain language
- **Log and capture** all interactions as a growing internal knowledge base
- Run as a **CLI tool** or a **web UI** (Gradio) with zero infrastructure

---

## 🎯 What It Does

| Feature | Description |
|---|---|
| 🤖 AI Q&A Agent | Answers questions on PCB manufacturing, IC substrates, HDI, DFM, AOI, impedance |
| 🗣️ AI Explainer | Breaks down ML, automation, Copilot concepts for non-technical audiences |
| 📋 Session Logger | Auto-saves every Q&A to `session_log.csv` for audit & knowledge capture |
| 📚 Knowledge Base | Tracks topics covered across sessions in `knowledge_base.json` |
| 🖥️ Dual Interface | Terminal (CLI) + Web UI (Gradio) — works in any environment |
| 💬 Multi-turn Chat | Remembers conversation context within each session |

---

## 🏭 AT&S Domain Coverage

The assistant has expert knowledge across:

```
PCB Manufacturing      IC Substrates          Digital & AI Topics
─────────────────      ─────────────          ───────────────────
• Layer stackup        • Build-up layers      • Machine Learning basics
• Copper plating       • Laser drilling       • Microsoft Copilot
• Impedance control    • Solder mask          • Process automation
• AOI inspection       • Flip-chip bonding    • AI in quality control
• DFM guidelines       • BIPV packaging       • Digital transformation
• HDI design rules     • Thermal management   • AI ethics & governance
• Gerber files         • Signal integrity     • PoC → production path
```

---

## 🚀 Quick Start

### Option 1 — Terminal (CLI)
```bash
git clone https://github.com/sanusi009/ats-ai-enablement
cd ats-ai-enablement
pip install -r requirements.txt
export ANTHROPIC_API_KEY="your-key-here"
python ats_ai_assistant.py
```

**Commands inside the assistant:**
```
demo   → runs 3 sample Q&As automatically
log    → shows recent session history  
quit   → exits and saves session
```

### Option 2 — Web UI (Gradio)
```bash
python gradio_app.py
# → opens at http://localhost:7860
```

### Option 3 — Google Colab
Upload `ats_ai_assistant.py`, install deps, and run — no local setup needed.

---

## 📁 Project Structure

```
ats-ai-enablement/
├── ats_ai_assistant.py   # Main CLI agent
├── gradio_app.py         # Web UI (Gradio)
├── requirements.txt      # Dependencies
├── knowledge_base.json   # Persisted session knowledge
├── session_log.csv       # Auto-generated interaction log
└── README.md
```

---

## 🏗️ Architecture

```
User Input (CLI or Web UI)
        │
        ▼
  Context Builder
  (conversation history)
        │
        ▼
  Anthropic Claude API
  (claude-3-haiku — fast, cost-efficient for PoC)
        │
        ▼
  Response Parser
        │
     ┌──┴──┐
     ▼     ▼
  Display  Logger
  (UI)    (CSV + JSON)
```

---

## 💡 Sample Questions

```
PCB / Engineering:
  "What is an IC substrate vs a regular PCB?"
  "What causes via cracking in HDI boards?"
  "How does impedance control affect signal integrity?"
  "What DFM rules matter most for high-volume production?"

AI Enablement (non-technical):
  "Explain machine learning to a factory floor worker."
  "What is Microsoft Copilot and how can it help me?"
  "How can AI help with quality inspection at AT&S?"
  "What's the difference between AI and automation?"
```

---

## 📊 PoC Results

After running 3 demo sessions:

| Metric | Value |
|---|---|
| Topics covered | 6 unique queries |
| Avg response time | ~1.2s (claude-3-haiku) |
| Session log entries | Auto-captured |
| Knowledge base size | Grows with each session |

---

## 🛠️ Tech Stack

`Python 3.10+` · `Anthropic Claude API` · `Gradio` · `CSV` · `JSON`

No database, no cloud infra — pure Python PoC deployable anywhere.

---

## 🔮 Potential Extensions

- [ ] Connect to AT&S internal SharePoint / Confluence for grounded answers
- [ ] Add Microsoft Copilot Studio integration
- [ ] Export knowledge base to PDF training materials
- [ ] Add role-based question routing (engineer vs. office staff)
- [ ] Integrate with Teams bot via Power Automate

---

## 👤 Author

**Sanusi Isiaka Olatunji**  
M.Sc. Data Science — University of Leoben, Austria  
[LinkedIn](https://linkedin.com/in/sanusi-olatunji-43990198) · [GitHub](https://github.com/sanusi009)

---

*Built as a proof-of-concept aligned with the AT&S Student Employee – Digital & AI Enablement role (Leoben, AT)*
