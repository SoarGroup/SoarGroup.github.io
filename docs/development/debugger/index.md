---
tags:
    - debugger
    - agent debugging
---

# Debugging Soar Agents

Soar has two graphical debuggers. Both connect to a Soar kernel through SML, so
they work with an agent that runs inside the debugger as well as with one that
runs inside your own environment.

-   [Soar Java Debugger](JavaDebugger.md): the debugger that ships with every
    Soar release. It shows the agent's trace next to configurable views of
    working memory, the goal stack and other values.
-   [Soar VS Code Extension](VSCodeExtension.md): a debugger for Visual Studio
    Code that shows the goal stack and working memory in VS Code's Run and Debug
    view. It also checks your rules against the datamap as you edit them.

|                                  | Java Debugger                           | VS Code Extension                                       |
| -------------------------------- | --------------------------------------- | ------------------------------------------------------- |
| Comes with Soar                  | Yes                                     | No, install it from the VS Code Marketplace             |
| Starts its own Soar kernel       | Yes, by default                         | Yes, from a launch configuration (needs a Soar install) |
| Connects to a running kernel     | Yes                                     | Yes                                                     |
| Shows the trace                  | Yes, in the main window                 | In the Debug Console, if VS Code started the agent      |
| Steps by decision cycle or phase | Yes                                     | Yes                                                     |
| Edits Soar code                  | No, use [VisualSoar][visualsoar]        | Yes, with datamap checks                                |

Without a graphical debugger, you can type the same commands into the Soar
command-line interface. The [CLI reference](../../reference/cli/index.md) lists
them all.

[visualsoar]: ../../downloads/agent_development_tools/visualsoar.md
