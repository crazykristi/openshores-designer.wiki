# Designing with an AI assistant

## Designing with an AI assistant (MCP)

The designer can let an AI assistant help design, through the Model Context
Protocol (MCP), which Claude Desktop, Claude Code and other AI apps use.
Started with `--mcp`, the designer opens its window as usual and takes
the AI's requests on its standard input and output. The AI app starts it
itself; add it to the app's MCP servers, for example in Claude Desktop's
`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "shipgen": {
      "command": "/path/to/shipgen-designer-x86_64.AppImage",
      "args": ["--mcp"]
    }
  }
}
```

(on Windows the `command` is the path to `shipgen-designer.exe`, with
its backslashes doubled), or in Claude Code:
`claude mcp add shipgen -- /path/to/shipgen-designer --mcp`.

### OpenCode

[OpenCode](https://opencode.ai) works with any model, local ones included.
The repository has a ready folder, `integrations/opencode`, with the server
set up, a **shipgen** agent that knows the plan's axes, units and the order
of work, and a `/ship <description>` command; its README says how to use it.
Or add the server to a project of your own:

```
opencode mcp add shipgen -- /path/to/shipgen-designer-x86_64.AppImage --mcp --mcp-folder designs
```

For smaller local models, set `"codemode": false` on the server in
`opencode.json`, so the model gets the designer's tools directly.

The AI gets simple tools that work in whole cells and rooms by name, not
triangles: draw a deck's hull outline, add a room of a type and size, put a
door between two rooms (or to the outside), join decks with a ladder or
stairs, place stations and berths, and check the plan for rooms nobody can
reach. It can see a deck as a text map or a picture, build the blueprint and
read its report, work out the expected stats, and save the plan and the
blueprint, and start a plan from a 3D model in the designs folder
(`import_model`, optionally fitted to the grid). It can also draw straight
edges and slopes (`add_line`), doors in floors and ceilings that may lead out
through the hull (`add_hatch`), walkways and outdoor stairs (`add_walkway`,
`add_outdoor_stairs`), vehicle spots that face a chosen way, space vehicle
launchers and recovery runways (`add_parking`), and set a colour's effect and
effect density (`set_paint`). From 0.4.0 it can also make a whole plan
from a style and a seed (`generate_plan`, see [Generated designs](Generated-designs))
and then change it. Every change shows in the window straight away and is one step
of the designer's undo, so any of it can be taken back.

Files are read and written in one folder only: `Shipgen designs` in your
documents, or the folder given with `--mcp-folder <folder>`. The expected
stats are a guide; check the design in the game before building it.

