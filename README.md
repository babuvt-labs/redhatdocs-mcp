# Red Hat Documentation MCP Server

A Model Context Protocol (MCP) server for searching and fetching Red Hat documentation. Provides AI assistants with structured access to official Red Hat content across `docs.redhat.com`, `access.redhat.com`, OpenShift, Ansible, and other Red Hat domains.

## Features

- **Search query generation** — builds optimized site-scoped queries for Red Hat documentation and support content
- **Content fetching** — retrieves documentation with a PDF-first strategy to handle JavaScript rendering issues on `docs.redhat.com`
- **Domain validation** — restricts requests to official Red Hat domains only (70+ whitelisted domains and subdomain patterns)
- **Stdio transport** — runs as a local MCP server via VS Code or any MCP-compatible client

## Tools

| Tool | Description |
|---|---|
| `search_redhat_content` | Generates optimized search queries scoped to Red Hat domains. Accepts `query`, `content_types` (`docs`, `access`, `all`), and `limit`. |
| `fetch_redhat_content` | Fetches content from a validated Red Hat URL. Supports `format_preference`: `auto` (PDF-first), `pdf`, or `html`. |

## Prerequisites

- Python 3.10+
- A virtual environment (recommended)

## Setup

```bash
# Create and activate a virtual environment
python3 -m venv env
source env/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## Usage

### VS Code (project-scoped)

The server is configured in `.vscode/mcp.json` and starts automatically when invoked from Copilot Chat. No manual startup needed — just open this project in VS Code and use the tools from the chat panel.

### Manual / CLI

```bash
source env/bin/activate
python redhat_docs.py
```

This starts the server in stdio mode, accepting JSON-RPC messages on stdin/stdout.

## Supported Red Hat Domains

The server validates all URLs against a whitelist of official Red Hat domains, including:

- `docs.redhat.com`, `access.redhat.com`, `console.redhat.com`
- `registry.redhat.io`, `quay.io`, `cdn.redhat.com`
- `docs.openshift.com`, `docs.ansible.com`
- `developers.redhat.com`, `security.redhat.com`, `cve.redhat.com`
- All `*.redhat.com`, `*.openshift.com`, `*.ansible.com` subdomains

## Project Structure

```
redhat_docs.py        # MCP server implementation
requirements.txt      # Python dependencies
.vscode/mcp.json      # VS Code MCP server configuration
env/                  # Python virtual environment (not committed)
```

## Notes

- `docs.redhat.com` pages often require JavaScript rendering. The server attempts PDF URLs first for reliable content extraction.
- Some `access.redhat.com` content requires Red Hat Customer Portal authentication.
- SSL verification is disabled to support lab/internal environments.
