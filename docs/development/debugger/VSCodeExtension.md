---
tags:
    - debugger
    - agent debugging
    - agent development
---

# Soar VS Code Extension

[Soar Development Tools][marketplace] is an extension for
[Visual Studio Code](https://code.visualstudio.com/) by the THA Embedded Systems
Lab. It adds two things to VS Code:

- A debugger that connects to a Soar kernel through SML and shows the agent's
  goal stack and working memory in VS Code's Run and Debug view.
- Editing support for Soar code: syntax highlighting, checks of your rules
  against the datamap, and the datamap and project structure of VisualSoar
  projects.

The source code is on [GitHub][repo] under the MIT license. Report problems in
the extension's [issue tracker][issues].

![The Soar VS Code extension debugging an agent: the goal stack in the Call Stack view and the selected state's working memory in the Variables view](./tha-embedded-systems-lab.soar-dev-tools.visual-wm-start-agent-debug.png)
/// caption
Debugging an agent with the Soar VS Code extension
///

![The visual data map of a blocks-world project: boxes for states, operators and other identifiers, connected by lines, next to the Project Structure and Datamap views](./tha-embedded-systems-lab.soar-dev-tools.datamap-graphical-view.png)
/// caption
The visual data map next to the Project Structure and Datamap views
///

## Installation

Install **Soar Development Tools** from the [VS Code Marketplace][marketplace]:
open the Extensions view (`Ctrl+Shift+X`), search for
`tha-embedded-systems-lab.soar-dev-tools` and select **Install**.

To install a specific version instead, download its `.vsix` file from the
[releases page][releases] and run:

```bash
code --install-extension soar-dev-tools-<version>.vsix
```

The extension does not include Soar. To start agents from VS Code, also
[install Soar](../../downloads/soar/latest.md) and set the path to its
command-line executable in the VS Code setting
`soar-dev-tools.executablePath.linux`, `soar-dev-tools.executablePath.macos` or
`soar-dev-tools.executablePath.windows`.

## Debugging an Agent

The debugger talks to a Soar kernel that accepts SML connections on a network
port, 12121 by default. It can start the kernel for you, or connect to one that
is already running.

### Start an Agent from VS Code

If a VisualSoar project is open, run **Soar: Start Agent and Debug** from the
Command Palette (`Ctrl+Shift+P`). The extension starts Soar, loads the
`<project>.soar` file next to the project's `.vsa.json` file, and attaches the
debugger.

To choose the file to load yourself, add a launch configuration to
`.vscode/launch.json` and start it from the Run and Debug view:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "soar-sml",
            "request": "launch",
            "name": "Soar: Start Agent",
            "sourceFile": "${workspaceFolder}/my-agent.soar",
            "port": 12121
        }
    ]
}
```

In both cases, the agent's trace appears in the Debug Console.

### Connect to a Running Kernel

Leave out `sourceFile` to connect to a kernel that is already running, for
example one that your environment creates:

```json
{
    "type": "soar-sml",
    "request": "launch",
    "name": "Soar: Connect SML Socket",
    "host": "127.0.0.1",
    "port": 12121,
    "agent": "soar"
}
```

Set `agent` to the name of the agent you want to debug.

### How Soar Appears in VS Code

The debugger maps VS Code's debugging concepts onto Soar:

| VS Code         | Soar                                                                   |
| --------------- | ---------------------------------------------------------------------- |
| Threads         | The agents in the kernel                                               |
| Call Stack      | The goal stack: the top state and its substates                        |
| Variables       | Working memory, the operator and the IO link of the selected state     |
| Continue        | `run`                                                                  |
| Pause           | `stop`                                                                 |
| Step Over       | One decision cycle (`run -d 1`)                                        |
| Step Into       | One phase (`run -p 1`)                                                 |
| Step Out        | Decision cycles until the current substate is gone (at most 1000)      |
| Restart         | `init-soar`                                                            |
| Watch and hover | Print the identifier or expression                                     |
| Debug Console   | Any Soar command, such as `print s1 -d 2` or `preferences s1 operator` |

Breakpoints on lines of Soar code are not supported. To choose where Soar
stops, pick a phase in the **Soar Stop Phase** view of the Run and Debug
sidebar. This sets [`soar stop-phase`](../../reference/cli/cmd_soar.md).

### Working Memory Graphs

**Soar: Show Working Memory Graph** opens working memory as a graph that
updates while you step through the agent. **Soar: Add Working Memory View**
opens another graph for a `print` command of your choice, such as
`print i1 -d 5` for the input link.

To open graphs when the session starts, list their `print` commands in the
launch configuration's `workingMemoryViews`. **Soar: Start Agent and Debug**
uses the setting `soar-dev-tools.workingMemory.defaultViews` instead.

### Launch Configuration Options

| Option               | Default     | Description                                                                                       |
| -------------------- | ----------- | ------------------------------------------------------------------------------------------------- |
| `host`               | `127.0.0.1` | Host of the Soar kernel.                                                                          |
| `port`               | `12121`     | Port of the Soar kernel.                                                                          |
| `agent`              | `soar`      | Agent to step and inspect.                                                                        |
| `printDepth`         | `2`         | Depth (`-d`) of the `print` commands behind the Variables and Watch views.                        |
| `printTree`          | `true`      | Adds `-t` to the `print` commands behind the Variables and Watch views.                           |
| `sourceFile`         |             | Absolute path of a file to load. If set, the extension starts Soar itself and connects to it.     |
| `soarExecutable`     |             | Soar executable for this configuration, instead of the `soar-dev-tools.executablePath.*` setting. |
| `listen`             | `true`      | Starts the Soar kernel in a new thread (`-l`). Only used with `sourceFile`.                       |
| `soarArgs`           | `[]`        | More arguments for the Soar executable. Only used with `sourceFile`.                              |
| `workingMemoryDepth` | `10`        | Depth of the goal stack's working memory graph.                                                   |
| `workingMemoryViews` | `[]`        | `print` commands to open as working memory graphs when the session starts.                        |

## Editing Soar Code

The extension also helps you write Soar code:

- Syntax highlighting for `.soar` files.
- Checks of your rules against the project's datamap each time you save. Rules
  that use an attribute the datamap does not contain are reported in the
  Problems panel.
- Datamap and project structure views for VisualSoar projects (`.vsa.json`).
  Projects stay compatible with [VisualSoar][visualsoar], so you can switch
  between the two tools.
- **Soar: Create New Soar Project** to start a new agent, and
  **Soar: Check Project** to run every check on the whole project.

The extension's [README][repo] describes these features in full.

## MCP Server

The extension includes an [MCP](https://modelcontextprotocol.io/) server. It lets
AI assistants in VS Code and Claude Code read and edit the datamap and project
structure, and connect to and control a running Soar kernel. The MCP server
needs Node.js 24.

## See Also

- [Soar Java Debugger](JavaDebugger.md): the debugger that comes with Soar,
  with links to its tutorials and reference.
- [Debugging Soar Agents](index.md): how the two debuggers compare.

[marketplace]: https://marketplace.visualstudio.com/items?itemName=tha-embedded-systems-lab.soar-dev-tools
[repo]: https://github.com/THA-Embedded-Systems-Lab/soar-code-extension
[issues]: https://github.com/THA-Embedded-Systems-Lab/soar-code-extension/issues
[releases]: https://github.com/THA-Embedded-Systems-Lab/soar-code-extension/releases
[visualsoar]: ../../downloads/agent_development_tools/visualsoar.md
