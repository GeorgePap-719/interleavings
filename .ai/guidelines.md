# Project Guide

This file provides guidance for AI agents working with code in this repository.

## JetBrains IDE MCP - MANDATORY for the project files and operations

**NEVER use these tools:** `Grep`, `Glob`, `Read`, `Edit`, `Write`, `Task(Explore)`.
**ALWAYS use JetBrains MCP equivalents instead.**

**Exception:** for paths outside the project (e.g., `~/.claude/`), use standard tools — MCP only works with project-relative paths.

**NEVER use `execute_terminal_command` tool.**
**ALWAYS use default `Bash` instead.**

Use other similar tools only if it is not possible to use the JetBrains IDE MCP, and you together with the user can't manage to make it work.

### Why MCP over standard tools?

**Synchronization with IDE:**
- Standard tools work with the filesystem directly, MCP works with IDE's view of files
- If a file is open in IDE with unsaved changes, standard `Read` sees the old disk version, while MCP sees current IDE buffer
- Standard `Write`/`Edit` may conflict with IDE's buffer or not be picked up immediately
- MCP changes integrate with IDE's undo history

**IDE capabilities:**
- `search_text` uses IntelliJ indexes — faster than grep on large codebases
- `rename_refactoring` understands code structure and updates all references correctly
- `get_symbol_info` provides type info, documentation, and declarations
- `get_file_problems` runs IntelliJ inspections beyond syntax checking

### MCP server configuration

The JetBrains IDE MCP server can be called as `jetbrains`, `idea`, `my-idea`, `my-idea-dev`, etc.
If there are many options for the JetBrains IDE MCP server, ask the user what MCP server to use.

### Tool mapping

| Instead of      | Use JetBrains MCP                    |
|-----------------|--------------------------------------|
| `Read`          | `read_file`                          |
| `Edit`, `Write` | `apply_patch`, `create_new_file`     |
| `Grep`          | `search_text`, `search_regex`        |
| `Glob`          | `search_file`                        |
| `Task(Explore)` | `list_directory_tree`, `search_text` |

### Additional MCP tools

- **Code analysis**: `get_symbol_info`, `get_file_problems` for understanding code
- **Refactoring**: `rename_refactoring` for symbol renaming (safer than text replacement)
- **Run configurations**: `get_run_configurations()` to discover, or `execute_run_configuration(name="...")` if name is known

### MANDATORY - Verify After Writing Code

Use JetBrains MCP `get_file_problems` with errorsOnly=false to check **source files** for warnings.
FIX any warnings related to the code changes made. You may ignore unrelated warnings.

**Exception:** do not run `get_file_problems` on test data files (e.g. `.kt` files with diagnostic markers like
`<!ERROR_NAME!>`) — they are not valid Kotlin, so inspections only produce bogus results.
Running the corresponding test is the verification for test data.

Run the relevant tests after making changes. Slowness is never a reason to skip. Fix failures before declaring done.