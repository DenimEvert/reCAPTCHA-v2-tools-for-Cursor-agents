# CapSolver MCP: reCAPTCHA v2 tools for Cursor agents

## What's new

- Expose CAPTCHA operations to Cursor through a standard MCP stdio server.
- Use `solve_captcha` for token-oriented workflows.
- Use browser tooling for Playwright-driven page interaction.
- Connect custom LLM frameworks through `capsolver-agent`.

## Why it matters

MCP keeps model decisions separate from technical execution. Agents receive a structured tool schema and result, while applications retain control over credentials, domain permissions, validation, retries, and logs.

## How to try it

```bash
pip install git+https://github.com/capsolver-ai/capsolver-core.git
pip install git+https://github.com/capsolver-ai/capsolver-mcp.git
```

For browser mode:

```bash
pip install "capsolver-mcp[browser] @ git+https://github.com/capsolver-ai/capsolver-mcp.git"
playwright install chromium
```

Add an MCP stdio server named `capsolver`, run `capsolver-mcp`, and pass `CAPSOLVER_API_KEY` through a protected environment variable.

> Use only in authorized workflows. Respect site terms, privacy requirements, traffic limits, and applicable laws.

## Links

- [capsolver-mcp](https://github.com/capsolver-ai/capsolver-mcp)
- [capsolver-core](https://github.com/capsolver-ai/capsolver-core)
- [capsolver-agent](https://github.com/capsolver-ai/capsolver-agent)
- [Model Context Protocol](https://modelcontextprotocol.io)
