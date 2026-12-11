# Assignment 4 — GenUX: A2UI, AG-UI, MCP Apps, JSON Render, OpenUI, Harness Integration

**Course:** CMPE-297, SJSU — Fall 2026
**Author:** Yashaswini Dinesh

One self-contained, runnable Colab notebook progressively demonstrating the
generative-UI (GenUX) stack, each concept shown across the same **4 modes**:
**static**, **declarative**, **open-ended**, and **mixed/hybrid**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yashaswinidinesh/Assignment-4-genux-a2ui-agui-mcp-openui/blob/main/Assignment4_GenUX_Demo.ipynb)

🔗 Direct link: https://colab.research.google.com/github/yashaswinidinesh/Assignment-4-genux-a2ui-agui-mcp-openui/blob/main/Assignment4_GenUX_Demo.ipynb

🎥 **Video:** [Watch the demo](https://drive.google.com/file/d/1Ag1H8tp4ACvNkJ5tZEaMGJ3yL-Z81RLQ/view?usp=share_link)

Reference used for the GenUX taxonomy/terminology: [dlmastery/simple-coding-harness/genui](https://github.com/dlmastery/simple-coding-harness/tree/main/genui).

## What's covered

| # | Section | Concept |
|---|---------|---------|
| 1 | Foundations | shared component catalog + declarative-tree renderer |
| 2 | Mode 1 | **Static UI** — fixed, hand-authored component tree |
| 3 | Mode 2 | **Declarative UI** — model emits a JSON tree, renderer controls what's drawn |
| 4 | Mode 3 | **Open-ended UX** — model emits raw HTML/CSS/JS, rendered in a sandboxed iframe |
| 5 | Mode 4 | **Mixed/hybrid** — declarative tree with an open-ended "escape hatch" node |
| 6 | AG-UI | streaming agent→UI protocol pattern: SSE-style events + JSON-Patch state deltas |
| 7 | MCP Apps | a **real** in-process MCP server + client (`mcp` SDK) with a tool call rendered as UI |
| 8 | OpenUI-style | open-ended generation retargeted to a component library (Tailwind) instead of raw HTML |
| 9 | Harness integration | a minimal orchestrator that routes a request to the right GenUX mode above |

## Why one notebook instead of separate apps

Each topic in the reference repo ships as its own Flask/Node server. To keep
everything runnable end-to-end inside a single Colab session (and therefore
inside one recorded walkthrough), this notebook reimplements the same
concepts and protocols in-process: a real MCP server/client over an in-memory
transport (not a mock), a simulated AG-UI event stream with real JSON-Patch
application, and a sandboxed-iframe renderer for open-ended HTML — the same
security pattern (`sandbox="allow-scripts"`, no `allow-same-origin`) real
GenUX front-ends use.

## Running it

The notebook runs **with no API key** using deterministic fallbacks for every
generation step, so you can execute top-to-bottom and see real output
immediately. Paste a free Gemini key ([get one here](https://aistudio.google.com/apikey))
in the cell near the top to see each generation step run live against the
model instead of its fallback.

```bash
# or run locally:
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute Assignment4_GenUX_Demo.ipynb
```
