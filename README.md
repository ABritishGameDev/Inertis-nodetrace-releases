<p align="center"><img src="assets/branding/banner.png" alt="NodeTrace by Inertis Studios: design, inspect and test gameplay logic. Free for Windows 10 and 11." width="100%"></p>

<h1 align="center">Inertis NodeTrace</h1>

<p align="center"><b>Design, inspect and test gameplay logic.</b><br>A free Windows app for Unreal Engine 5 developers. Build Blueprint-style logic, watch it run node by node, and test it against as many situations as you like without starting the engine.</p>

<p align="center">
<a href="https://github.com/ABritishGameDev/inertis-nodetrace-releases/releases/download/v1.0-rc20/NodeTrace_Setup.exe"><img src="assets/branding/button-download.png" alt="Download NodeTrace 1.0-rc20 for Windows" height="46"></a>
</p>

<p align="center">
<b>Free</b> · Public preview (release candidate) · Windows 10 or 11, 64-bit · 309 MB download<br>
<a href="https://inertisstudios.co.uk/software/nodetrace">Website</a> · <a href="docs/getting-started.md">Getting started</a> · <a href="docs/features.md">Documentation</a> · <a href="https://github.com/ABritishGameDev/inertis-nodetrace-releases/releases">All releases</a> · <a href="https://ko-fi.com/inertisstudios">Support on Ko-fi</a>
</p>

<p align="center"><img src="assets/screenshots/01-main-workspace.png" alt="NodeTrace showing a sword crafting graph after a run. The Branch node "Room for the sword?" is highlighted, the wires it used are lit, and the Variable Watch panel lists the final value of every variable." width="100%"></p>

## What does it do?

NodeTrace is a workspace for gameplay logic: the "if the door is locked and the player has the key, open it" part of a game. You lay the logic out as a node graph that reads like a Blueprint, press **Play**, and see which nodes ran, in which order, and what every variable ended up as.

Then you save the situations you care about as **test scenarios**, with the result you expect, and run all of them with one click whenever you change the graph.

NodeTrace runs supported logic in its own simulator. It is a companion to Unreal Engine, not a replacement for testing in it.

## Why would I use it?

- **You are designing a system** and want to prove the rules work before building assets, levels and UI around them.
- **A branch goes the wrong way** and you want to see the exact node where it happened, with the values it saw.
- **You keep breaking old cases.** Save them once as scenarios and re-run the lot after every change.
- **You are learning Blueprints** and want to step through flow, branches and variables one node at a time.
- **You are planning AI.** Try Behaviour Tree and state logic against made-up conditions before wiring up a pawn.

## See it in action

**Follow a run node by node.** Each step highlights the node, the wire taken and the log entry.

<img src="assets/demonstrations/follow-execution.gif" alt="NodeTrace stepping through the sword crafting graph, highlighting each node and wire in turn" width="100%">

**Find the branch that went wrong.** A breakpoint pauses the run so you can read the values at that moment.

<img src="assets/demonstrations/find-the-wrong-branch.gif" alt="NodeTrace pausing at a breakpoint on the path that gives the ingots back when the inventory is full" width="100%">

**Compare situations side by side.** NodeTrace marks the first node where the runs part, and the values behind it.

<img src="assets/screenshots/16-compare-scenarios.png" alt="Compare scenarios with four damage cases side by side. The Defeated? branch is marked as the first difference between an ordinary hit and one that does more damage than the character has health" width="100%">

**Keep every case as a test.** One fails on the first draft, and passes after the fix.

<img src="assets/demonstrations/compare-scenarios.gif" alt="Test Lab with one failing crafting test, then Repair Lab showing it fixed with nothing else broken" width="100%">

<sub>Recorded from the 1.0-rc20 build on Windows. Pauses between steps are set for reading, not real-time speed. [Watch the overview video](assets/demonstrations/overview.mp4).</sub>

## Why use NodeTrace alongside Unreal Engine?

A fair question we were asked: *how is this different from A/B testing my logic in the engine?*

In the engine you usually set the inputs by hand, press Play, get the character to the right spot, and watch. Then you change one value and do it again. That is the only way to test the real thing, but it is slow for pure rules, and nothing remembers the cases you checked last week.

NodeTrace keeps every case. You write "2 ingots, inventory full, expect a sword" once. After that, all your cases run together, and any that no longer give the expected answer are flagged.

| | NodeTrace 1.0-rc20 | Unreal Engine |
| --- | --- | --- |
| **Graph design** | Quick sketching with a supported set of nodes. No project needed | Full Blueprint editor and every node |
| **Working without the engine** | Yes. Opens a small project file, offline | No. Needs the editor and your project |
| **Watching a run** | Every step is recorded. Step forwards and backwards through it afterwards | Live wire highlighting and breakpoints in the Blueprint debugger |
| **Variables** | First, previous and current values, every change, and the node that made it | Watch values and hover while paused |
| **Side by side comparison** | Built in: up to twelve situations, or two versions of a graph, with the first difference marked | Run each case yourself and compare by eye |
| **Reusable scenarios** | Built in: inputs plus expected results, saved with the project | Possible with functional or automation tests that you build |
| **Regression testing** | Run the whole suite with one click, with branch coverage | Automation framework, more setup, tests the real game |
| **Debugging** | Breakpoints with conditions, replay and stepping in the simulator | Breakpoints and stepping in the real game |
| **Documentation** | Export comparisons and test results as Markdown, CSV or JSON | Comments in the graph and source control |
| **Runtime accuracy** | Simulated. A subset of nodes, with some differences in behaviour | **The real behaviour** |
| **Physics, collision, movement, animation, networking** | Not simulated | **Required** |
| **Engine features, plugins and your own C++** | Not run | **Required** |

**Unreal Engine is still essential** for anything that depends on the world, timing, physics, replication or native code, and for the final check of every feature. NodeTrace is for getting the rules right first.

### Walkthrough: can the player craft a sword?

A sword costs two iron ingots and needs one free inventory slot. Using up a whole stack frees its slot. That last rule is easy to miss.

| Scenario | Ingots | Free slots | What should happen |
| --- | --- | --- | --- |
| **A** | 2 | 1 | Sword crafted |
| **B** | 2 | 0 | Sword crafted, because using both ingots frees a slot |
| **C** | 3 | 0 | Not crafted. One ingot is left, so the slot is still taken |
| **D** | 1 | 1 | Not crafted, not enough iron |

The [crafting bug example](examples/crafting-bug.json) holds two versions of this graph. The first draft checks for a free slot *before* using the ingots. It looks right, and A, C and D all pass. **Scenario B fails**, and Test Lab says so: it expected 1 sword and got 0.

<img src="assets/screenshots/05-test-scenarios.png" alt="Test Lab with eight tests. Test B on the first draft has failed: the result was false instead of true, and Swords was 0 instead of 1" width="100%">

The fixed graph uses the ingots first, then checks for room, and gives the ingots back if there is none. All four scenarios pass. Repair Lab shows the before and after for every saved test, so you can see the fix broke nothing else.

<img src="assets/screenshots/06-before-after.png" alt="Repair Lab listing each saved test with its result before and after the fix" width="100%">

[Try it yourself in about five minutes](docs/getting-started.md).

## Features

| | |
| --- | --- |
| <img src="assets/screenshots/04-breakpoint-debugging.png" alt="A run paused at a breakpoint in the crafting graph"> **Debugger.** Pause at breakpoints, step, continue, and look back through recorded steps. | <img src="assets/screenshots/17-diagnostics.png" alt="Diagnostics explaining that a value changes part way through a reload graph, with a suggested fix"> **Diagnostics.** Says what is wrong, why it matters and what to try. Rules of thumb are marked as potential issues. |
| <img src="assets/screenshots/07-branch-coverage.png" alt="Branch coverage table showing which true and false paths the scenarios have used"> **Branch coverage.** Shows which true and false paths your scenarios have never reached. | <img src="assets/screenshots/08-behaviour-tree.png" alt="A blacksmith Behaviour Tree with the Serve the customer task highlighted"> **AI logic.** Build and simulate Behaviour Trees and simple state graphs. |
| <img src="assets/screenshots/15-examples.png" alt="Example library with a locked door graph, how it works, and a broken copy to fix"> **Ten examples.** Doors, crafting, shops, damage, quests and more. Six have a broken copy, so you can practise finding the bug. | <img src="assets/screenshots/18-test-lab.png" alt="Test Lab with groups and a failed test showing the expected and actual health"> **Test Lab.** Groups, history, "used to pass", and reports you can share. |
| <img src="assets/screenshots/11-feature-designer.png" alt="Feature Designer showing a purchase check with its variables and proposed tests"> **Feature Designer.** Start from a built-in pattern that arrives with tests. | <img src="assets/screenshots/14-unreal-bridge.png" alt="Unreal Bridge workspace for connecting to an Unreal project"> **Unreal Bridge (experimental).** Read a snapshot of a project through an optional plugin you compile yourself. |

[See every feature](docs/features.md)

## Getting started

1. Install NodeTrace and open it.
2. Open **Examples** and choose **Crafting and resources**.
3. Press **Compare its scenarios** to see where the four cases part.
4. Press **Compare with the broken copy** to find the mistake in the other version.
5. Open the graph, press **Play**, and follow the numbered route.

The full version is in [Getting started](docs/getting-started.md).

## System requirements

| | |
| --- | --- |
| **Operating system** | Windows 10 or 11, 64-bit |
| **Download** | 309 MB |
| **Installed size** | 33 MB, plus Microsoft WebView2 if Windows does not already have it |
| **Other downloads** | None. Everything needed is in the installer, including the Microsoft WebView2 runtime |
| **Graphics card** | No particular card needed |
| **Internet** | Not needed after download |
| **Unreal Engine** | Not needed. Only the optional plugin uses it |

No minimum processor or memory has been measured yet. [More detail](docs/system-requirements.md)

## Installation

1. [Download `NodeTrace_Setup.exe`](https://github.com/ABritishGameDev/inertis-nodetrace-releases/releases/download/v1.0-rc20/NodeTrace_Setup.exe) from this repository.
2. Run it. It installs for your user account and does not need administrator rights in normal use.
3. The installer is **not code-signed yet**, so SmartScreen may warn about an unknown publisher. If you downloaded it from this page, choose **More info**, then **Run anyway**. Keep your antivirus on.

SHA-256: `2efad02845d9bdce501409eb1c9efdf028b0150725ea6a330c560a6ccde0c53f`

[Checking the file, updating and uninstalling](INSTALLATION.md)

## Compatibility

NodeTrace supports a chosen set of nodes: flow control, variables, maths, comparisons, text, arrays, maps, vectors, function calls, Behaviour Trees and flat state graphs. Anything it does not understand is reported as **unsupported** and is never counted as a pass. [Compatibility tables](docs/compatibility.md)

## Included examples

Ten examples are built into the app under **Examples**. Three larger medieval workshop projects are in [`examples/`](examples). [How to open them](docs/examples.md)

## Frequently asked questions

**Is it really free?** Yes. No account, trial or locked features.

**Does it run my Unreal project?** No. It runs its own graphs, or a simplified copy of a graph read through the optional plugin.

**Will it change my Unreal assets?** The app never writes to your assets. The experimental plugin only creates new assets, and only when you export a plan and run its command yourself.

**Does it support Verse or Unreal Engine 6?** No. Epic's plans may change, and we will not advertise support for something we have not tested.

[More questions](FAQ.md)

## Known limitations

- Simulation covers part of Blueprint behaviour, and some details such as number handling and delays differ from the engine.
- The Unreal plugin is supplied as C++ source that has **not been compiled or tested by us** against a specific engine version.
- Tested on Windows build machines so far, not yet on a wide range of PCs.

[Full list](docs/known-limitations.md)

## Reporting bugs

[Report a bug](https://github.com/ABritishGameDev/inertis-nodetrace-releases/issues/new?template=bug-report.yml). The form asks for your version, Windows version and steps. Please leave out passwords, personal details and confidential project files. Security problems go through [SECURITY.md](SECURITY.md), not a public issue.

## Requesting features

[Suggest a feature](https://github.com/ABritishGameDev/inertis-nodetrace-releases/issues/new?template=feature-request.yml). The most useful requests describe the problem you are trying to solve and what you do today instead.

## Roadmap

Next up are testing on more PCs, a plugin checked against named Unreal Engine versions, and a code-signed installer. The full list, with released and planned work kept apart, is in [ROADMAP.md](ROADMAP.md).

## Support development

NodeTrace is free, with no accounts, adverts, subscriptions or locked features. If it saves you time you can [support Inertis Studios on Ko-fi](https://ko-fi.com/inertisstudios). Donations are optional and unlock nothing.

## Inertis Studios

[Website](https://inertisstudios.co.uk/) · [YouTube](https://www.youtube.com/@InertisStudios) · Other free apps: [Folio](https://github.com/ABritishGameDev/inertis-folio-releases) (organise creative assets), [Voice Studio](https://github.com/ABritishGameDev/inertis-voice-studio-releases) (generate speech locally)

<sub>Inertis NodeTrace is proprietary freeware, © 2026 Inertis Studios Ltd. This repository holds installers and documentation, not source code. See [LICENSE.md](LICENSE.md) and [PRIVACY.md](PRIVACY.md). Unreal and Unreal Engine are trademarks or registered trademarks of Epic Games, Inc. in the United States of America and elsewhere. NodeTrace is an independent product and is not affiliated with or endorsed by Epic Games.</sub>
