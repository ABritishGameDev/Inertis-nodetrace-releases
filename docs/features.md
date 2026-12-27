# Features

Everything on this page is in the public 1.0-rc20 build. Planned work is in the [roadmap](../ROADMAP.md).

## Blueprint Editor

<img src="../assets/screenshots/02-whole-graph.png" alt="The complete sword crafting graph fitted to the window" width="100%">

- Drag between pins to connect nodes. Right-click for a searchable list of supported nodes.
- Typed pins, comments, copy and paste, undo and redo, tabs and a minimap.
- **Find in Unreal** shows the matching Unreal node name for a selected node, marked as a reference that has not been checked against the engine.

## Runs, stepping and breakpoints

<img src="../assets/screenshots/04-breakpoint-debugging.png" alt="A run paused at a breakpoint" width="100%">

- Every run is recorded. Step forwards and backwards through it.
- Pause, continue and stop. Set a breakpoint on any node.
- **Replay** follows the numbered route at the speed you choose. Paths that were not used are dimmed.
- Breakpoints can have a condition, such as pausing only when Health is 0 or less.
- **Variable Watch** shows first, previous and current values, every change, and the nodes that read or set each variable.
- Every result is labelled as simulated.

## Compare Scenarios

<img src="../assets/screenshots/16-compare-scenarios.png" alt="Four damage cases side by side with the first difference marked" width="100%">

- Up to twelve situations side by side, with one as the baseline.
- Or run the same situations through two versions of a graph.
- See the first node where runs part, and compare values, branches and results.
- Save scenarios, and export the comparison as Markdown, CSV or JSON.

## Test Lab

<img src="../assets/screenshots/18-test-lab.png" alt="Test Lab with groups and the details of a failed test" width="100%">

- Fill in what each value starts as and should end as. No JSON needed.
- Groups, earlier runs, and a mark on tests that used to pass.
- A failure names the node it started at and can be replayed on the graph.
- Results are passed, failed, unsupported or no checks. Reports in Markdown, CSV, JSON and JUnit.

## Examples

<img src="../assets/screenshots/15-examples.png" alt="Example library" width="100%">

Doors, crafting, inventory, damage, stamina, ammunition, weather, quests, NPC decisions and shops. Each has an explanation and scenarios. Six have a broken copy.

## Repair Lab

<img src="../assets/screenshots/06-before-after.png" alt="Repair Lab comparing results before and after a change" width="100%">

Compares every saved test before and after a proposed change. A change can only be applied if it fixes a failing test and breaks nothing that passed.

## QA and Profiler

<img src="../assets/screenshots/07-branch-coverage.png" alt="Scenario results and branch coverage" width="100%">

Shows which true and false paths your tests have used. The times shown are for NodeTrace's own simulator, not Unreal Engine.

## Diagnostics

<img src="../assets/screenshots/17-diagnostics.png" alt="Diagnostics explaining a potential issue in a reload graph" width="100%">

Finds missing links and values, nodes that can never run, unused variables, loops with no way out, conditions that never change and more. Each finding explains the problem, suggests a fix and links to the node. Rules of thumb are marked as **potential issues**. **Compile / Validate** in the editor runs the structural checks.

## Behaviour Trees and states

<img src="../assets/screenshots/08-behaviour-tree.png" alt="A Behaviour Tree for a blacksmith" width="100%">

Build and simulate trees with Blackboard values, conditions and services, plus flat state graphs. Movement, sight and combat are stand-ins, not engine behaviour.

## Feature Designer and Blueprint Architect

<img src="../assets/screenshots/12-blueprint-architect.png" alt="Blueprint Architect showing a proposed guard system with nine passing tests" width="100%">

Built-in patterns for common systems. They arrive with variables, assumptions and tests for you to review before adding anything. The patterns are fixed: your description is kept as a note and is not interpreted unless you connect a local AI model, which is experimental.

## Node Library

<img src="../assets/screenshots/13-node-library.png" alt="Node Library listing supported nodes" width="100%">

Look up supported nodes and the Unreal nodes they correspond to.

## Unreal Bridge (experimental)

<img src="../assets/screenshots/14-unreal-bridge.png" alt="Unreal Bridge workspace" width="100%">

Imports a snapshot written by the optional plugin, and can start your project's existing automation tests. See [Compatibility](compatibility.md) for its real status.
