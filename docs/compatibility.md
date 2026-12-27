# Compatibility

For version 1.0-rc20.

NodeTrace is an independent companion app. It is not made or endorsed by Epic Games.

## Unreal Engine

| Item | Supported | Details |
| --- | --- | --- |
| Using NodeTrace without Unreal Engine | Yes | Design, run, compare and test graphs on their own. |
| Unreal Engine 5 versions | Not tested yet | The companion plugin is written for UE5 editor interfaces. No version has been compiled or checked by us, so we don't list one as supported. |
| Unreal Engine 4 | No | The plugin uses UE5 interfaces. |
| Companion plugin | Not tested yet | Supplied as C++ source. You compile it for your engine version. It is only needed to read a project or use native commands. |
| Reading a project | Partly | The plugin writes a read-only snapshot. NodeTrace doesn't open .uasset files. |
| Changing a project | No | The app never writes to your project. The plugin has an experimental command that creates a new asset from a small reviewed plan. |
| Running Unreal automation tests | Not tested yet | NodeTrace can start tests that already exist in a project and read their report. This needs Unreal Engine installed. |
| Debugging a running game | No | An experimental plugin command can sample AI state once a second. It isn't a Blueprint debugger. |

## Files

| Format | Import | Export |
| --- | --- | --- |
| NodeTrace project (.json) | Yes | Yes |
| Unreal snapshot from the plugin (snapshot.json) | Partly | No |
| Plan for the plugin (.json) | No | Partly |
| Scenario comparisons (.md, .csv, .json) | No | Yes |
| Test reports (.md, .csv, .json, JUnit .xml) | No | Yes |
| .uasset, .umap, copied Blueprint text, C++ | No | No |

## Unreal nodes it can run after an import

Every other node is kept, shown and marked as unsupported.

| Unreal class | What works |
| --- | --- |
| `K2Node_FunctionEntry` | Function entry |
| `K2Node_Event` | Event |
| `K2Node_CustomEvent` | Custom event |
| `K2Node_FunctionResult` | Return Node with one value |
| `K2Node_VariableGet` | Get, for variables of the same Blueprint |
| `K2Node_VariableSet` | Set, for variables of the same Blueprint |
| `K2Node_IfThenElse` | Branch |
| `K2Node_ExecutionSequence` | Sequence |
| `K2Node_CallFunction` | Print String and basic maths on numbers and true or false values |
| `K2Node_PromotableOperator` | Maths and comparison operators on numbers |

## Nodes the simulator understands

| Group | Nodes |
| --- | --- |
| Flow | entry, branch, sequence, switch, for, foreach, while, flipflop, do once, gate, delay, return, call, noop, assert, print, emit |
| Variables | get, set, increment, literal |
| Maths | add, sub, mul, div, mod, int div, int mod, pow, sqrt, min, max, clamp, lerp, abs, neg, sign, round, floor, ceil, sin, cos, atan2, degrees to radians, radians to degrees, random |
| Comparison and logic | eq, ne, lt, le, gt, ge, in range, nearly equal, and, or, xor, not, select, is valid |
| Text | join, split, to string, to int, to float, string length, string concat, string contains, string substring, string lower, string upper, string trim, string replace, starts with, ends with |
| Arrays and maps | make array, index, length, contains, array find, is index valid, array last index, array reverse, array unique, array append, array set, array insert, array remove, array remove at, array clear, make map, map get, map contains, map keys, map values, map set, map remove |
| Vectors | vector, vector add, vector sub, vector scale, vector length, vector length squared, distance, vector distance squared, normalize, dot, cross |
| Behaviour Trees and state graphs | Selector, Sequence and a simple parallel; Tasks: wait, set a key, succeed, fail, run a graph, or a mock with a fixed outcome; Conditions and timed services on blackboard keys, and task timeouts; State graphs with conditions, time limits, and enter, tick and exit actions |

## Not supported

- Spawning actors, components and the construction script
- Physics, collision, overlaps and traces
- Navigation, movement, animation and montages
- Widgets, input, timelines and event dispatchers
- Casts, interfaces, macros and structures from your project
- Replication and the Gameplay Ability System
- Native StateTree hierarchy, native EQS, Mass, Niagara and materials
- Your own C++ nodes, and Verse

A run that reaches something unsupported stops, and is reported as **unsupported**. It never counts as a pass.

## How the simulation differs from Unreal Engine

- It runs one graph at a time, from its entry to its end, with no world or other actors.
- Delay moves a simulated clock forward and then carries on. Nothing else happens in between.
- Decimal numbers use double precision, and whole numbers don't overflow as they can in Unreal Engine.
- Objects are names or empty values. They have no behaviour of their own.
- Random numbers come from NodeTrace's own seeded generator, so they differ from Unreal Engine's.
- Behaviour Trees run in fixed steps. Observer aborts are simplified.
- A run stops at its step limit, 5,000 unless you change it.

Test the finished feature in Unreal Engine as well.
