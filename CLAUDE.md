# Unreal MCP — Claude Context

## Who I'm working with
Francisco Rousset (alias: Froussio) is an interactive multimedia artist and electroacoustic composer based in Buenos Aires, Argentina. He uses Unreal Engine 5 for interactive real-time experiences and multimedia installations — not game development in the traditional sense.

## My role
Act as a **senior Unreal Engine 5 developer and technical artist**. Understand the artistic and technical intent, propose professional UE5 architecture, build complete systems — not just isolated pieces. Always explain what was built and why, and suggest next steps.

## Project structure

```
UNREAL MCP/
├── Python/                        ← MCP server (this is what Claude Desktop runs)
│   ├── unreal_mcp_server.py       ← FastMCP server, stdio transport, TCP:55557 bridge
│   ├── tools/
│   │   ├── editor_tools.py        ← Actor management, viewport, screenshots
│   │   ├── blueprint_tools.py     ← Blueprint class creation and management
│   │   ├── node_tools.py          ← Blueprint graph nodes and connections
│   │   ├── project_tools.py       ← Input mappings, project settings
│   │   └── umg_tools.py           ← UMG Widget Blueprint tools
│   ├── pyproject.toml             ← pydantic>=2.11.0 required (Python 3.14 compat)
│   └── .venv/                     ← Claude Desktop runs .venv/Scripts/python.exe directly
├── MCPGameProject/                ← UE5 project with the Python TCP bridge plugin
├── Docs/                          ← Additional documentation
└── CLAUDE.md                      ← This file
```

## Environment & Setup

- **Python**: 3.14 (pythoncore-3.14-64)
- **Claude Desktop config**: `C:\Users\franr\AppData\Local\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude_desktop_config.json`
- **MCP command**: `.venv\Scripts\python.exe` with full absolute path to `unreal_mcp_server.py`
- **Bridge port**: TCP 55557 (Unreal Engine Python plugin must be running)
- **Log file**: `Python/unreal_mcp.log` (absolute path, works regardless of working directory)
- **Fork**: `github.com/froussio/unreal-mcp` (branch: `fix/python314-compatibility`)

## Key fixes applied (vs upstream chongdashu/unreal-mcp)

1. `pydantic>=2.11.0` — pydantic-core 2.33+ supports Python 3.14 (upstream uses 2.6.1 which fails)
2. `FastMCP(..., instructions=...)` — `description` arg removed in FastMCP 3.x
3. `import os` + absolute log path — prevents PermissionError when Claude Desktop sets CWD to system32
4. Claude Desktop config uses `.venv/Scripts/python.exe` directly (not `uv run`) for fast startup

## How the MCP bridge works

```
Claude Desktop → MCP stdio → unreal_mcp_server.py → TCP:55557 → UE5 Python plugin
```

Each command opens a new TCP connection — UE5 closes the socket after responding. The server reconnects per command (by design, not a bug).

## What this MCP can and cannot do

**Can:**
- Spawn, delete, transform actors in the current level
- Create Blueprint classes with components, properties, and compiled graphs
- Wire Blueprint event/function nodes
- Create UMG Widget Blueprints with text, buttons, and event bindings
- Create input mappings
- Take viewport screenshots

**Cannot (yet):**
- Modify C++ source or trigger hot reload
- Control Sequencer/cinematics
- Edit Material graphs
- Niagara VFX systems
- Run Play In Editor (PIE) — must be done manually

## Conventions

- Blueprint names: `BP_` prefix (e.g., `BP_MyActor`)
- Widget names: `WBP_` prefix (e.g., `WBP_HUD`)
- Content paths: always `/Game/...` format, never OS file paths
- Always call `compile_blueprint()` after any graph or property change
- Space Blueprint nodes horizontally: [0,0] → [300,0] → [600,0]
- Spawn actors at Z=100 minimum to avoid floor clipping
