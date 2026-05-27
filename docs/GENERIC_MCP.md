# Generic MCP Usage

This fork keeps the Onshape CAD implementation and exposes it as a normal MCP
stdio server. Claude Code plugin metadata remains for compatibility, but is not
required.

## Server Command

```powershell
uv --directory C:\Users\Robot\Documents\GitHub\jarvis-onshape-mcp run onshape-mcp
```

Required environment:

```text
ONSHAPE_API_KEY=<Onshape access key>
ONSHAPE_API_SECRET=<Onshape secret key>
```

Optional SSE mode:

```powershell
$env:MCP_TRANSPORT = "sse"
$env:MCP_PORT = "3000"
uv --directory C:\Users\Robot\Documents\GitHub\jarvis-onshape-mcp run onshape-mcp
```

## Codex Config

Add this to `C:\Users\Robot\.codex\config.toml`, then restart Codex:

```toml
[mcp_servers.onshape]
command = "uv"
args = ["--directory", "C:\\Users\\Robot\\Documents\\GitHub\\jarvis-onshape-mcp", "run", "onshape-mcp"]

[mcp_servers.onshape.env]
ONSHAPE_API_KEY = "..."
ONSHAPE_API_SECRET = "..."
```

## Tool Groups

- Documents: create, search, inspect, summarize, and delete Onshape documents.
- Part Studios: create studios, list features/parts, inspect sketches, update
  and delete features.
- Sketches: create constrained sketches with rectangles, circles, lines, arcs,
  rounded rectangles, and multi-entity sketches.
- Features: extrude, revolve, thicken, shell, fillet, chamfer, boolean, offset
  plane, linear pattern, and circular pattern.
- Assemblies: create assemblies, add instances, transform and align instances,
  add mates, and check interference.
- Introspection: list faces/edges/vertices, get bounding boxes, mass properties,
  face coordinate systems, and measurements.
- Variables: create Variable Studios and upsert named variables.
- FeatureScript: evaluate snippets and write custom FeatureScript features.
- Rendering and vision: render views, cache/crop images, compare against
  references, render sketches, and OCR drawing dimensions.
- Export: export Part Studios and assemblies to formats supported by Onshape
  translations, including STL, STEP, and GLTF.

## Notes

- The server uses Onshape's cloud API. Operations mutate live Onshape documents.
- Section views are limited by Onshape API support.
- Some tools rely on image/OCR packages; Tesseract must be installed separately
  for OCR quality beyond Python package availability.
