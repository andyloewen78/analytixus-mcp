# Analytixus MCP Server

[Analytixus](https://analytixus.de) is a metadata-driven development platform built around **DnAML** (Data and Analytics
Markup Language) — you model your data sources, transformations, and documentation once, and
generate SQL, pipelines, and docs from that single model instead of maintaining them by hand.

This MCP server exposes an Analytixus DnAML repository to any MCP-compatible client — Claude
Desktop, Cursor, VS Code Copilot Chat, or your own tooling — so an AI assistant can read and write
your metadata model directly.

> This repository hosts documentation and configuration guidance for the Analytixus MCP server.
> The server itself is distributed as a self-contained executable and as a .NET tool (see below).

## What it does

- **Browse the repository tree** — list solutions, sources, and objects in a DnAML model.
- **Search the repository** — find nodes by name or type, or by DnAML content and sections
  (columns, origins, references, documentation, load, consumers); results keep their parent
  context. Use `maxDepth` on the tree tool to keep large repositories manageable.
- **Read and write DnAML nodes** — fetch a single object's definition, create or update objects
  under a source or folder.
- **Solution management** — list available solutions, add/rename/delete them.

## Installation

**Option 1 — self-contained download (no runtime required).** Pre-built archives for Windows,
macOS, and Linux are available on request from the Analytixus team.

**Option 2 — .NET global tool** (requires the .NET 8 runtime):

```bash
dotnet tool install --global Analytixus.Mcp
```

This installs the `analytixus-mcp` command.

## Configuration

### Claude Desktop

Add to `claude_desktop_config.json`:

- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "analytixus": {
      "command": "analytixus-mcp",
      "args": ["--stdio"],
      "env": {
        "ANALYTIXUS_SOLUTION_PATH": "/path/to/your/dnaml-solution",
        "ANALYTIXUS_SOLUTION_NAME": "YourSolutionName"
      }
    }
  }
}
```

(If you installed the self-contained archive instead of the .NET tool, use the full path to the
extracted `Analytixus.Mcp` executable as `command`.)

### VS Code (Copilot Chat)

**Option A — via the MCP Servers gallery (recommended):**

1. Open the Extensions panel (Ctrl+Shift+X), switch to the **MCP Servers** tab, search for
   *Analytixus*, and click **Install + Enable**.  
   VS Code adds an entry to your user-level `mcp.json` automatically — but without the required
   environment variables yet.

2. Open `mcp.json` and add an `env` key to the installed entry — leave `command`, `args`,
   `gallery`, and `version` exactly as VS Code wrote them:
   - Windows: `%APPDATA%\Code\User\mcp.json`
   - macOS: `~/Library/Application Support/Code/User/mcp.json`
   - Linux: `~/.config/Code/User/mcp.json`

   ```json
   {
     "servers": {
       "de.analytixus/analytixus-mcp": {
         "type": "stdio",
         "command": "dnx",
         "args": ["Analytixus.Mcp@0.8.10", "--yes"],
         "gallery": "https://api.mcp.github.com",
         "version": "0.8.10",
         "env": {
           "ANALYTIXUS_SOLUTION_PATH": "/path/to/your/dnaml-solution",
           "ANALYTIXUS_SOLUTION_NAME": "YourSolutionName"
         }
       }
     }
   }
   ```

   (The version number in `args` and `version` is whatever VS Code installed — keep it as-is.)

**Option B — manual config** (install the .NET global tool first:
`dotnet tool install --global Analytixus.Mcp`):

Add to `mcp.json`:

```json
{
  "servers": {
    "analytixus": {
      "type": "stdio",
      "command": "analytixus-mcp",
      "args": ["--stdio"],
      "env": {
        "ANALYTIXUS_SOLUTION_PATH": "/path/to/your/dnaml-solution",
        "ANALYTIXUS_SOLUTION_NAME": "YourSolutionName"
      }
    }
  }
}
```

### Roo Code / Cline / other VS Code AI extensions

These extensions manage their own MCP server lists independently of VS Code's built-in `mcp.json`.
Open each extension's MCP settings and add a server entry with `command: analytixus-mcp`,
`args: ["--stdio"]`, and the same `env` variables shown above.

### Claude Code (CLI)

```bash
claude mcp add --env ANALYTIXUS_SOLUTION_PATH=/path/to/your/dnaml-solution \
  --env ANALYTIXUS_SOLUTION_NAME=YourSolutionName --scope user \
  analytixus -- analytixus-mcp --stdio
```

### Environment variables

| Variable | Purpose |
|---|---|
| `ANALYTIXUS_SOLUTION_PATH` | Path to the DnAML solution's root folder. |
| `ANALYTIXUS_SOLUTION_NAME` | Name of the solution — pins this server instance to it. |
| `ANALYTIXUS_TOOL_PROFILE` | `readonly` (read, search, check only) \| `modeling` (plus write and partial changes, no delete, no solution/telemetry changes) \| `full` (default). |
| `ANALYTIXUS_TOOLS_ALLOW` / `ANALYTIXUS_TOOLS_DENY` | Comma-separated tool names (`*` wildcard) added to / removed from the profile. **Deny wins** over allow and profile. |
| `ANALYTIXUS_LOG_LEVEL` | `Trace`\|`Debug`\|`Info`\|`Warn`\|`Error`\|`Fatal` (default `Info`). |

## Tools

| Tool | Purpose |
|---|---|
| `solutions_list` | Registered solutions (only the pinned one when `ANALYTIXUS_SOLUTION_*` is set) |
| `repository_get_tree` | Repository tree of a solution. Use `maxDepth` (e.g. `1`) on large repositories to limit output |
| `repository_search` | Search nodes by name and/or node type (`Table`, `View`, `Source`, `Folder`, `Schema`, ...); the name accepts wildcards (`Store_*`, `*Supplier*`, `?`, SQL-style `%`); returns a hierarchical result including parents (object nodes carry their `objectType`), or with `resultFormat: "list"` a compact paged list (`limit`, `offset`; no file paths); `matchMode: "token"` matches whole name parts (`Product` finds `..._Product_Hist1`, not `..._Production_...`) |
| `repository_search_content` | Search by DnAML content (`text`) and/or section presence (`hasColumns`, `hasOrigins`, `hasReferences`, `hasDocumentation`, `hasLoad`, `hasConsumers`); each hit reports why it matched (`MatchContext`); also supports `resultFormat: "list"`, `limit`/`offset` and `matchMode: "token"` |
| `repository_read_node`, `repository_read_node_recursive` | Read a node (or a node with all descendants) as DnAML or XML |
| `repository_validate_node` | Dry run of `repository_write_node`, nothing is written. Each problem is a diagnostic with `line`/`column` (1-based, a tab is one character), `code`, `found`, `expected`, the line text and a `hint` how to fix it. Then references are checked: unknown objects/columns in ORIGINS, JOIN conditions, mappings and REFERENCES give `DNAML-REF-OBJECT` / `DNAML-REF-COLUMN` with similar existing names in `suggestions`; `referenceCheck`: `warn` (default), `error`, `off` |
| `repository_write_node` | Validate and write DnAML to an existing node (renames are detected); failures carry the same `diagnostics` as `repository_validate_node`; accepts `referenceCheck` |
| `repository_describe_node` | Short overview of one object: type, sections, columns, primary/business key, references, origin objects, description |
| `repository_read_node` with `sections` | Read only parts of an object (`documentation`, `load`, `columns`, `origins`, `consumers`, `references`) |
| `repository_columns` | Add, change, remove or rename **one column** (`upsert` / `remove` / `rename`); rest of the text stays untouched, Ordinals are renumbered |
| `repository_references` | Add, change or remove **one reference** (`upsert` / `remove`); the REFERENCES block is always kept `[freeze]`; idempotent (`changed: false`) |
| `repository_suggest_references`, `repository_check_references` | Suggest missing references from key columns (filters for object type, folder/layer and schema per side) and check existing ones (the check also reports the ORIGINS/JOIN findings of `repository_validate_node` as warnings) |
| `repository_documentation`, `repository_properties` | Set or remove documentation fields / object properties |
| `repository_edit_node` | Search-and-replace edits (`edits: [{oldText,newText}]`, each oldText exactly once); all-or-nothing, validated like `repository_write_node` |
| `repository_find_usages`, `repository_rename_preview` | Who uses an object or column; impact of a rename (preview only) |
| `get_dnaml_examples` | Short copy-ready DnAML examples per topic |
| `repository_add_folder`, `repository_add_source` | Create folders and sources |
| `repository_add_node_under_folder`, `repository_add_node_under_source` | Create a node and return its `nodeId`; with `dnamlContent` the content is checked first and the node is created and written in one step (invalid content: nothing is created) |
| `repository_delete_node`, `repository_delete_folder_recursive`, `repository_delete_source_recursive` | Delete (irreversible) |
| `get_dnaml_reference` | DnAML syntax reference |
| `solution_add`, `solution_delete`, `solution_rename` | Solution management — only exposed when the server is **not** pinned to one solution |

Logs are written to `logs/` next to the tool. In `--stdio` mode stderr only receives `Warn` and
above (never stdout — that is the JSON-RPC channel).

### Results, errors and metadata (0.8.9)

- A tool call that could not do what was asked answers with `isError: true`; the JSON content (`success: false`, `error`, `diagnostics`) stays as the explanation. Every change tool uses the field name `success`.
- Reads return the file text unchanged: `repository_read_node` with `sections` returns whole lines of the file, `repository_describe_node` reports data types as written (`DECIMAL(18,2)`) and the node Id as `objectId`.
- When the server is bound to one solution (`ANALYTIXUS_SOLUTION_NAME`), `solutionName` is not needed (since 0.8.10 it no longer appears in the tool schemas; it is still accepted).
- Answers contain no absolute paths of this computer.
- `initialize` returns short `instructions`; every tool has a `title` and annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`), and the tool list is ordered: search, read, check, write, create, delete.


### Checks and answers (0.8.10)

- Every call is checked against the tool's input schema before it runs. A missing, wrongly typed, unknown, empty or out-of-range parameter, or a value outside the allowed list, is refused with `isError: true` and the reason (parameter name, allowed values); nothing is changed. The answer keeps the tool's usual error form.
- The schemas list the allowed values (`enum`), `minimum` and `additionalProperties: false`; `schema` and `catalog` of the add-node tools are optional.
- Writing never overwrites silently: names with `.`, `/`, `\` or spaces are refused, a rename onto an existing Id is refused, and adding under a missing folder or source is refused. Line breaks in the text may be LF or CRLF; the file keeps its own style.
- Deleting reports `referencedBy` (other objects that still refer to what was deleted) and `deleted` / `deletedCount`; creating a folder or source reports `nodeId` and `created`.
- Reads never answer with an empty success; searching from an unknown `rootNodeId` is an error; `repository_describe_node` names the node kind when the node is not an object.
- An answer longer than `ANALYTIXUS_MAX_RESPONSE_CHARS` (default 100000) is replaced by a short error that names the real size.
- All messages are in English.

## Learn more

Visit [analytixus.de](https://analytixus.de) for more about the Analytixus platform.
