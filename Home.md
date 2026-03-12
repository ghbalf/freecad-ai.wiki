# FreeCAD AI -- AI-Powered 3D Modeling Assistant

> **Alpha software** -- this project is in early development. Expect rough edges, breaking changes, and the occasional FreeCAD crash from LLM-generated code. Save your work frequently.

FreeCAD AI is a workbench that adds an AI chat assistant to [FreeCAD](https://www.freecad.org/). Describe what you want to build in plain language and the assistant creates 3D models using structured tool calls or generated Python code. It supports multiple LLM providers, reusable skills, and project-level instructions -- all with zero external Python dependencies.

![FreeCAD AI workbench overview](https://raw.githubusercontent.com/wiki/ghbalf/freecad-ai/images/workbench-active.png)

## Key Features

- **Chat interface** -- dock widget with streaming LLM responses
- **Plan / Act modes** -- review generated code before execution (Plan) or let the assistant execute automatically (Act)
- **33 built-in tools** -- structured FreeCAD operations (sketch, pad, pocket, revolve, loft, sweep, fillet, chamfer, shell, patterns, mirror, boolean, viewport control, etc.) wrapped in undo transactions
- **6 built-in skills** -- reusable instruction sets invoked via `/command` (enclosure, gear, fastener holes, thread inserts, lattice, skill-creator)
- **Thinking mode** -- enable LLM reasoning chains (Off / On / Extended) for complex multi-step tasks
- **Context compacting** -- automatically summarizes older messages when approaching context limits
- **Session resume** -- conversations auto-save; reload any of the last 20 sessions
- **Multiple LLM providers** -- Ollama, Anthropic, OpenAI, Gemini, OpenRouter, or any OpenAI-compatible endpoint
- **AGENTS.md support** -- project-level instructions with include directives and variable substitution
- **User extension tools** -- register your own Python functions as LLM-callable tools (`.py` or `.FCMacro`)
- **MCP integration** -- connect external Model Context Protocol servers to extend available tools
- **Zero external dependencies** -- uses only Python stdlib (`urllib`, `json`, `threading`, `ssl`)

## Quick Start

1. **[[Installation]]** -- clone or symlink the repo into FreeCAD's Mod directory
2. **[[Configuration]]** -- select a provider, enter your API key, test the connection
3. **[[Getting Started]]** -- open the chat panel and build your first model

Requires FreeCAD 1.0+ and an LLM provider (local Ollama or a cloud API key).

## Supported Providers

| Provider | API Key | Notes |
|----------|---------|-------|
| Ollama | No | Local models, default `http://localhost:11434` |
| Anthropic | Yes | Claude models via native API |
| OpenAI | Yes | GPT and o-series models |
| Gemini | Yes | Google AI via OpenAI-compatible endpoint |
| OpenRouter | Yes | Multi-provider gateway |
| Custom | Varies | Any OpenAI-compatible endpoint |

## Tutorials

- **[[Tutorial: Simple Box]]** -- create a parametric box from scratch (beginner)
- **[[Tutorial: Enclosure]]** -- build an electronics enclosure with lid and snap-fit (intermediate)
- **[[Tutorial: Gear]]** -- generate an involute spur gear (intermediate)

See **[[Tutorials]]** for the full list.

## License

[LGPL-2.1](https://github.com/alexfigueroa/freecad-ai/blob/master/LICENSE)
