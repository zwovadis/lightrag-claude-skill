# lightrag-claude-skill

A [Claude Code](https://claude.ai/code) skill for querying the [LightRAG](https://github.com/HKUDS/LightRAG) REST API.

## Prerequisites

You need a running LightRAG instance. Clone and start it first:

```bash
git clone https://github.com/HKUDS/LightRAG.git
cd LightRAG
make dev
cp env.example .env  # configure LLM + embedding
make env-base
lightrag-server
```

## Installation

Copy the skill into your LightRAG project directory:

```bash
cp -r .claude/skills/lightrag-query /path/to/LightRAG/.claude/skills/
```

Or clone this repo directly into your LightRAG `.claude/skills/` folder:

```bash
cd /path/to/LightRAG
git clone https://github.com/zwovadis/lightrag-claude-skill .claude/skills-tmp
cp -r .claude/skills-tmp/.claude/skills/lightrag-query .claude/skills/
rm -rf .claude/skills-tmp
```

## Usage

In any Claude Code session inside your LightRAG directory:

```
/lightrag-query
```

The skill covers:
- All three query endpoints: `POST /query`, `POST /query/stream`, `POST /query/data`
- Authentication (Bearer token / API key)
- All query modes (`mix`, `hybrid`, `local`, `global`, `naive`, `bypass`)
- Full parameter reference with defaults
- Common mistakes and how to avoid them
