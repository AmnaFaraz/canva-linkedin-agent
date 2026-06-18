# Canva LinkedIn Agent

Automate the creation of high-engagement LinkedIn posts and matching Canva visuals using Antigravity IDE and the Canva MCP (Model Context Protocol) server.

## Folder Structure

```text
canva-linkedin-agent/
├── skills/
│   ├── linkedin-post/
│   │   └── SKILL.md          # Strategy and rules for writing LinkedIn copy
│   └── canva-design/
│       └── SKILL.md          # Brand guidelines, typography, and layout rules
├── prompts/
│   └── run-pipeline.md       # Master pipeline orchestrator
└── README.md                 # Project overview
```

## How It Works

This system leverages two specialized AI skills to automate a multi-step content pipeline:

1. **LinkedIn Post Generation**: Writes posts following a strict HOOK → CONTEXT → INSIGHT → TAKEAWAY → CTA structure, keeping sentence lengths under 18 words and ensuring no banned corporate buzzwords are used.
2. **Canva Design Optimization**: Converts the post's tone and type into a design theme (e.g., "Reflective/Story" maps to Deep Navy background with Gold accents) and triggers the Canva MCP server to build the graphics.
3. **Pipeline Orchestration**: The prompt in `prompts/run-pipeline.md` guides the agent to perform the text drafting, parameter extraction, Canva API calls, and final export in a single run.

## Setup & Execution

### 1. Canva MCP Server Connection
Ensure that your Canva MCP server is registered in your `mcp_config.json` configuration file.

### 2. Run the Pipeline
Provide the agent with the master pipeline prompt in `prompts/run-pipeline.md` along with your target topic:

```markdown
Run the pipeline in canva-linkedin-agent/prompts/run-pipeline.md for this topic:
"[Your Topic Here]"
```

The agent will write the copy, generate the design via Canva, customize colors, and output the copy-paste text alongside the design export link.
