<h1 align="center">LLM Wiki</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Karpathy_LLM_Wiki-blue" alt="Architecture" />
  <img src="https://img.shields.io/badge/Format-Markdown-000000?logo=markdown" alt="Format" />
  <img src="https://img.shields.io/badge/Agent-Enabled-brightgreen" alt="Agent Enabled" />
  <img src="https://img.shields.io/badge/Version_Control-Git-F05032?logo=git" alt="Version Control" />
  <img src="https://img.shields.io/badge/Integrations-MCP_Ready-blueviolet" alt="Integrations" />
  <img src="https://img.shields.io/badge/Maintenance-Automated-success" alt="Maintenance" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License" />
</p>

An autonomous, personal knowledge base structured as an LLM Wiki, inspired by Andrej Karpathy's architecture. Rather than relying on traditional Retrieval-Augmented Generation (RAG) pipelines, this repository is designed to be maintained entirely by an AI agent (such as Claude Cowork or OpenAI Codex) with direct filesystem access.

## Features

- **Agent-Driven Maintenance**: Knowledge is synthesized, organized, and maintained natively by an AI agent editing Markdown files.
- **Procedural Workflows**: Strict Standard Operating Procedures (SOPs) govern initialization, knowledge ingestion, and periodic maintenance.
- **Automated Routing**: Agents detect the `ingest` command and dynamically select between supervised and standard ingestion workflows based on the repository's maturity (file count in `sources/`).
- **Source Traceability**: Every extracted fact retains a strict attribution link back to its original raw material.
- **Lifecycle Management**: Built-in quarterly refresh protocols to flag outdated entries and move stale pages to an archive.

## Tech Stack

- **Storage**: Plaintext Markdown
- **Version Control**: Git
- **Data Ingestion**: Model Context Protocol (MCP) integrations (e.g., Fireflies, HubSpot, Gmail)

## Project Structure

```text
sources/                           Raw, unedited source files (transcripts, emails, PDFs)
wiki/                              Synthesized knowledge base
├── AGENTS.md                      Core system prompt and constraints for the AI agent
├── index.md                       Wiki table of contents / sitemap
├── archive/                       Archived pages (inactive > 12 months)
└── procedures/                    Standard Operating Procedures (SOPs)
    ├── start.md                   Initial configuration interview
    ├── ingest-supervised.md       Supervised ingestion prompt (first 100 sources)
    ├── ingest-standard.md         Automated ingestion prompt (stable schema)
    └── refresh.md                 Quarterly maintenance and audit prompt
```

## Installation

This repository requires no standard dependencies or build steps. It must be cloned into an environment where an AI agent has filesystem read/write permissions.

```bash
git clone <repository_url>
cd wiki-proto
```

## Usage

The wiki operates through natural language commands and prompt templates provided to your AI agent.

### 1. Initialization
Provide the agent with the contents of `wiki/procedures/start.md`. The agent will conduct an interview regarding your organizational structure and automatically configure `AGENTS.md` and `index.md`.

### 2. Knowledge Ingestion
Provide raw text, files, or MCP references to the agent along with the `ingest` command. 
The agent will automatically evaluate the state of the repository and execute the appropriate procedure:
- **< 100 Sources**: The agent executes `ingest-supervised.md`, generating a diff for review before saving.
- **≥ 100 Sources**: The agent executes `ingest-standard.md`, writing changes automatically and returning a summary report.

### 3. Quarterly Refresh
To maintain the health of the wiki, trigger the refresh procedure on the 15th of the last month of every quarter by referencing `wiki/procedures/refresh.md`. The agent will flag entries older than 6 months and propose archival for pages inactive for over 12 months.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
