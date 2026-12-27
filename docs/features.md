# Features

Everything on this page is in the public 1.0-rc19 build. Planned work is in the [roadmap](../ROADMAP.md).

## Blueprint Editor

<img src="../assets/screenshots/02-whole-graph.png" alt="The complete sword crafting graph fitted to the window" width="100%">

- Drag between pins to connect nodes. Right-click for a searchable list of supported nodes.
- Typed pins, comments, copy and paste, undo and redo, tabs and a minimap.
- **Find in Unreal** shows the matching Unreal node name for a selected node, marked as a reference that has not been checked against the engine.

## Runs, stepping and breakpoints

<img src="../assets/screenshots/04-breakpoint-debugging.png" alt="A run paused at a breakpoint" width="100%">

- Every run is recorded. Step forwards and backwards through it.
- Pause, continue and stop. Set a breakpoint on any node.
- **Variable Watch** shows the values, and the **Execution Log** shows each change.
- Every result is labelled as simulated.

## Test Lab

<img src="../assets/screenshots/05-test-scenarios.png" alt="Test Lab with saved scenarios and results" width="100%">

- Save scenarios with inputs, timed events and expected results.
- Run them all together. Results are passed, failed, unsupported or unasserted.
- **Generate boundary probes** suggests edge cases to consider.
- Export results as JSON.

## Repair Lab

<img src="../assets/screenshots/06-before-after.png" alt="Repair Lab comparing results before and after a change" width="100%">

Compares every saved test before and after a proposed change. A change can only be applied if it fixes a failing test and breaks nothing that passed.

## QA and Profiler

<img src="../assets/screenshots/07-branch-coverage.png" alt="Scenario results and branch coverage" width="100%">

Shows which true and false paths your tests have used. The times shown are for NodeTrace's own simulator, not Unreal Engine.

## Diagnostics

<img src="../assets/screenshots/10-diagnostics.png" alt="Diagnostics for a shop graph with deliberate mistakes" width="100%">

**Compile / Validate** finds missing execution targets, missing data sources, unsupported nodes and nodes that cannot be reached.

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
