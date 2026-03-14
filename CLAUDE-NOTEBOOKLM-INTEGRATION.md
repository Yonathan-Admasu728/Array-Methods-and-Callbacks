# Claude Code + NotebookLM Integration Guide

A comprehensive guide to connecting Claude Code with Google NotebookLM for a powerful research-to-code workflow.

---

## Why Combine Them?

| Tool | Strength |
|------|----------|
| **Claude Code** | Code generation, refactoring, debugging, terminal access, file editing |
| **NotebookLM** | Source-grounded research, citation-backed answers, zero hallucinations from your docs |

Together they create a **research-to-code pipeline** where NotebookLM grounds your understanding in real sources and Claude Code turns that understanding into working software.

---

## Integration Options (Pick One)

### Option A: MCP Server (Recommended)

The MCP (Model Context Protocol) approach gives Claude Code direct access to your NotebookLM notebooks as a tool.

#### Option A1: `notebooklm-mcp-cli` by jacob-bd

**Install:**
```bash
pip install notebooklm-mcp-cli
# or
uv tool install notebooklm-mcp-cli
```

**Configure for Claude Code (automatic):**
```bash
nlm setup add claude-code
```

**Authenticate (one-time browser login):**
```bash
nlm auth login
```

**Restart Claude Code** or use `/mcp` to reconnect.

> Warning: This MCP provides ~35 tools. Disable it when not using NotebookLM to save context window. In Claude Code, use `@notebooklm-mcp` to toggle.

**Repo:** [github.com/jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli)

---

#### Option A2: `notebooklm-mcp` by PleasePrompto

**Quick start:**
```bash
claude mcp add notebooklm npx notebooklm-mcp@latest
```

Features persistent sessions and works with Claude Code, Codex, Cursor, and other MCP clients.

**Repo:** [github.com/PleasePrompto/notebooklm-mcp](https://github.com/PleasePrompto/notebooklm-mcp)

---

### Option B: Claude Code Skill

#### `notebooklm-skill` by PleasePrompto

A dedicated Claude Code skill that uses browser automation to query your NotebookLM notebooks.

> **Requirement:** Only works with local Claude Code installations (not web UI).

**Install:**
```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/PleasePrompto/notebooklm-skill notebooklm
```

**Setup dependencies:**
```bash
cd ~/.claude/skills/notebooklm
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m patchright install chromium
```

**Authenticate:**
```bash
python scripts/run.py auth_manager.py setup
```

**Verify:** Open Claude Code and ask: *"What are my skills?"*

**Repo:** [github.com/PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill)

---

### Option C: Python API + Agentic Skill

#### `notebooklm-py` by teng-lin

Full programmatic access to NotebookLM features via Python, CLI, and AI agents.

**Install:**
```bash
pip install notebooklm-py
pip install "notebooklm-py[browser]"   # for first-time login
playwright install chromium
```

**Authenticate:**
```bash
notebooklm login
```

**Install Claude Code skill:**
```bash
notebooklm skill install
```

**Verify:**
```bash
notebooklm skill status
```

Then use natural language in Claude Code: *"Create a notebook about this project"*, *"/notebooklm generate quiz"*.

**Repo:** [github.com/teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py)

---

## Workflow: Best of Both Worlds

### Step 1: Load Your Knowledge into NotebookLM

Upload your sources into a NotebookLM notebook:
- Project documentation, architecture docs, API specs
- Relevant research papers or articles
- Codebase README and design documents
- Framework/library documentation

### Step 2: Research with Grounded Answers

Use the integration to ask NotebookLM questions from within Claude Code:

```
> Ask NotebookLM: "What authentication pattern does our API use?"
> Ask NotebookLM: "How does the data pipeline handle failures?"
> Ask NotebookLM: "What are the key design decisions in the architecture doc?"
```

NotebookLM answers **only from your uploaded sources** with citations. No hallucinations.

### Step 3: Code with Claude Code Using Grounded Context

Take the grounded answers and feed them into your coding workflow:

```
> Based on the auth pattern from our docs, implement the login endpoint
> Using the pipeline design from architecture.md, add error retry logic
> Following the API spec, create the new /users endpoint
```

### Step 4: Iterate

```
Research (NotebookLM) -> Understand -> Code (Claude Code) -> Test -> Repeat
```

---

## Example Workflow for This Project

This repo is a JavaScript learning project about array methods. Here's how you'd use the integration:

1. **Upload** the `README.md` and `index.js` to a NotebookLM notebook
2. **Ask NotebookLM:** *"What array methods does Task 3 require?"* -- get grounded answer with citations
3. **Tell Claude Code:** *"Implement getYears() using the .map() method as described in the requirements"*
4. **Ask NotebookLM:** *"What should the expected output of getWinners() look like?"* -- verify against source docs
5. **Tell Claude Code:** *"Run the tests and fix any failures"*

---

## Comparison Table

| Feature | MCP (A1/A2) | Skill (B) | Python API (C) |
|---------|-------------|-----------|----------------|
| Setup complexity | Low | Medium | Medium |
| Works in web UI | Yes (A2) | No | No |
| Multi-client support | Yes | Claude Code only | Yes |
| Context window cost | High (~35 tools) | Low | Low |
| Browser automation | No | Yes | Yes |
| Persistent auth | Yes | Yes | Yes |
| Content generation | Yes | Query only | Yes (audio, video, quizzes) |

---

## Important Caveats

- All unofficial integrations use **undocumented Google APIs** that can break without notice
- Best for **prototyping, research, and personal projects**
- Google offers an official **NotebookLM Enterprise API** (alpha) for production use, but it requires a Google Cloud project
- Re-authenticate if you encounter auth errors: `nlm auth login` or `notebooklm login`
- For concurrent agents, set unique `NOTEBOOKLM_HOME` per agent to avoid context conflicts

---

## Sources

- [notebooklm-mcp-cli (GitHub)](https://github.com/jacob-bd/notebooklm-mcp-cli)
- [notebooklm-mcp by PleasePrompto (GitHub)](https://github.com/PleasePrompto/notebooklm-mcp)
- [notebooklm-skill by PleasePrompto (GitHub)](https://github.com/PleasePrompto/notebooklm-skill)
- [notebooklm-py by teng-lin (GitHub)](https://github.com/teng-lin/notebooklm-py)
- [NotebookLM Enterprise API (Google Cloud)](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks)
- [NotebookLM + Claude Code Dev Workflow](https://www.mejba.me/blog/notebooklm-claude-code-dev-workflow)
- [XDA: NotebookLM connects to Claude through MCP](https://www.xda-developers.com/notebooklm-connects-to-claude-through-mcp/)
- [How I Connected NotebookLM to Claude (Setup Guide)](https://aimaker.substack.com/p/notebooklm-mcp-claude-setup-guide-research-workflow)
- [NotebookLM-py CLI Tool (Medium)](https://medium.com/@tentenco/notebooklm-py-the-cli-tool-that-unlocks-google-notebooklm-1de7106fd7ca)
