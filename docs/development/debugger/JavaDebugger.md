---
tags:
    - debugger
    - agent debugging
---

# Soar Java Debugger

The Soar Java Debugger is the graphical debugger that comes with every Soar
release. It shows the agent's trace, takes Soar commands, and keeps views of
working memory, the goal stack and other values up to date as the agent runs.
It can run an agent in its own Soar kernel, or connect through SML to an agent
that runs inside an environment, on the same computer or on another one.

This page collects the debugger's documentation from across this site. If you
have not used the debugger before, start with the
[Introduction to the Soar Debugger][intro].

## Getting Started

1.  Download Soar from the [downloads page](../../downloads/soar/latest.md).
    The debugger needs Java 11 or newer.
2.  Start the debugger with `SoarJavaDebugger.bat` on Windows or
    `SoarJavaDebugger.sh` on Linux and macOS. Both scripts are in the top
    folder of the Soar release. The [Quick Start](../../home/QuickStart.md)
    covers the setup in more detail.
3.  Take the tour in the [Introduction to the Soar Debugger][intro].

## Tutorials

-   [Introduction to the Soar Debugger][intro]: the windows, agents and
    kernels, [using the debugger with an environment][intro-env],
    [connecting and disconnecting][intro-connect],
    [layouts and properties][intro-custom], and
    [known limitations][intro-limits].
-   [Soar Tutorial, Part I][tut1-debugger]: create an agent, load rules into the
    debugger and run them. The section [Examining Working Memory][tut1-wm]
    shows how to inspect the agent's state.
-   [Soar Tutorial, Part II](../../tutorials/soar_tutorial/02.md): run an agent
    in the Eaters environment and follow it in the debugger.
-   [SML Quick Start Guide][sml-debugger]: write an environment that works
    well when a debugger is connected to it.

## Reference

-   [Command-line options for the Java Debugger and CLI][cli-options]: start
    options such as `-remote`, `-source` and `-layout`.
-   [Soar User Interface](../../soar_manual/09_SoarUserInterface.md), chapter 9
    of the Soar Manual: every command you can type into the debugger.
-   Commands you will use most while debugging:
    [`run`](../../reference/cli/cmd_run.md),
    [`print`](../../reference/cli/cmd_print.md),
    [`trace`](../../reference/cli/cmd_trace.md),
    [`preferences`](../../reference/cli/cmd_preferences.md),
    [`wm`](../../reference/cli/cmd_wm.md),
    [`production`](../../reference/cli/cmd_production.md) and
    [`explain`](../../reference/cli/cmd_explain.md).
-   [Release notes](../../downloads/soar/latest.md#debugger): debugger changes
    in Soar 9.6.4.

## Troubleshooting

The [Technical FAQ](../SoarTechnicalFAQ.md#using-the-soar-java-debugger) answers
common questions about the debugger:

-   [What command line options does the debugger accept?][faq-options]
-   [The debugger slows down and runs out of memory after a long run][faq-memory]
-   [Using the debugger with the graphical demos or another Soar application][faq-demos]
-   [Pasting a production into the debugger][faq-paste]

Report bugs in the [Soar issue tracker](https://github.com/SoarGroup/Soar/issues).

## Background

These Soar Workshop talks explain the debugger's design and how to use it:

| Workshop                                          | Speaker         | Talk                                                     |
| ------------------------------------------------- | --------------- | -------------------------------------------------------- |
| [24th Soar Workshop](../../workshops/24/index.md) | Douglas Pearson | [Java Soar Debugger][ws24]                               |
| [25th Soar Workshop](../../workshops/25/index.md) | Douglas Pearson | [A New Soar Debugger in Java][ws25-new]                  |
| [25th Soar Workshop](../../workshops/25/index.md) | Douglas Pearson | [The Inside Story on the Java Debugger][ws25-inside]     |
| [28th Soar Workshop](../../workshops/28.md)       | Bob Marinier    | [Useful Things to Know About Soar and the Java Debugger][ws28] |
| [33rd Soar Workshop](../../workshops/33.md)       | Aaron Mininger  | [Improving the Soar Debugger][ws33]                      |

## Source Code

The debugger's source code is in the
[`Java/Debugger`](https://github.com/SoarGroup/Soar/tree/development/Java/Debugger)
folder of the Soar repository. Its
[download page](../../downloads/agent_development_tools/soar_debugger.md) lists
the people who developed it.

## See Also

-   [Soar VS Code Extension](VSCodeExtension.md): debug Soar agents in Visual
    Studio Code.
-   [Debugging Soar Agents](index.md): how the two debuggers compare.

[intro]: ../../tutorials/IntroSoarDebugger/index.md
[intro-env]: ../../tutorials/IntroSoarDebugger/index.md#using-the-debugger-with-an-environment
[intro-connect]: ../../tutorials/IntroSoarDebugger/index.md#connecting-and-disconnecting
[intro-custom]: ../../tutorials/IntroSoarDebugger/index.md#customizing-the-debugger
[intro-limits]: ../../tutorials/IntroSoarDebugger/index.md#known-limitations
[tut1-debugger]: ../../tutorials/soar_tutorial/01.md#creating-a-soar-agent-and-using-the-soar-debugger
[tut1-wm]: ../../tutorials/soar_tutorial/01.md#examining-working-memory
[sml-debugger]: ../../tutorials/SMLQuickStartGuide.md#integrating-with-other-clients-esp-the-debugger
[cli-options]: ../../reference/CommandLineOptionsForDebuggerAndCLI.md
[faq-options]: ../SoarTechnicalFAQ.md#what-command-line-options-does-the-debugger-accept
[faq-memory]: ../SoarTechnicalFAQ.md#if-i-run-the-debugger-for-a-while-it-starts-to-slow-down-stutter-and-then-crashes-or-runs-out-of-memory
[faq-demos]: ../SoarTechnicalFAQ.md#how-do-i-use-the-debugger-with-the-graphical-demos-like-javatoh-and-javamissionaries-or-any-other-soar-application
[faq-paste]: ../SoarTechnicalFAQ.md#how-can-i-copypaste-a-production-into-the-debugger
[ws24]: https://raw.githubusercontent.com/SoarGroup/website-downloads/main/workshops/24/proceedings/PAPERS/PearsonD/Pearson-Soar24-Debugger.ppt
[ws25-new]: https://raw.githubusercontent.com/SoarGroup/website-downloads/main/workshops/25/proceedings/ppt/23%20-%20Pearson-Soar25-NewDebugger.ppt
[ws25-inside]: https://raw.githubusercontent.com/SoarGroup/website-downloads/main/workshops/25/proceedings/ppt/34%20-%20Pearson-Soar25-InsideDebugger.ppt
[ws28]: https://raw.githubusercontent.com/SoarGroup/website-downloads/main/workshops/28/marinier2.pdf
[ws33]: https://raw.githubusercontent.com/SoarGroup/website-downloads/main/workshops/33/files/Mininger_Improving%20Soar%20Debugging.pdf
