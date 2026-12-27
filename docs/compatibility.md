# Compatibility

For version 1.0-rc19.

## Unreal Engine

| Item | Status |
| --- | --- |
| Engine versions | Written against Unreal Engine 5.5 era editor interfaces. **No version has been verified** |
| NodeTrace without Unreal | Fully supported |
| Companion plugin | Supplied as C++ source. You compile it. Not yet compiled or tested by us |
| Reading a project | Through the plugin, which writes a snapshot. `.uasset` files are not read directly |
| Writing to a project | The app never writes assets. The plugin has an experimental command that creates new assets from a small exported plan |
| Live debugging of a running game | Not supported. An experimental plugin command can sample AI state once a second |

## Import and export

| Format | Import | Export |
| --- | --- | --- |
| NodeTrace project (`.json`) | Yes | Yes |
| Plugin snapshot (`snapshot.json`) | Yes, read-only and simplified | No |
| Test results and reports (`.json`) | No | Yes |
| Native plan (`.json`, for the plugin) | No | Yes, a small set of nodes |
| `.uasset`, copied Blueprint text, C++ | No | No |

## Nodes the simulator understands

| Group | Supported |
| --- | --- |
| Flow | Event entry, Branch, Sequence, Switch, For, For Each, While, FlipFlop, Do Once, Gate, Delay (simulated time), Return, function calls between NodeTrace graphs |
| Variables | Get, Set, increment |
| Maths | Add, subtract, multiply, divide, whole-number divide and remainder, power, square root, min, max, clamp, lerp, round, floor, ceil, sin, cos, atan2, random |
| Comparison and logic | Equal, not equal, greater, less, in range, nearly equal, And, Or, Xor, Not, Select |
| Text | Join, split, length, contains, starts and ends with, replace, substring, upper, lower, trim |
| Arrays and maps | Make, get, set, add, insert, remove, clear, find, contains, length, reverse, unique, keys, values |
| Vectors | Make, add, subtract, scale, length, distance, normalise, dot, cross |
| Behaviour Trees | Selector, Sequence, simple parallel, tasks, conditions, services, waits, timeouts |
| State graphs | States, transitions with conditions and time, enter, tick and exit actions |

## Not supported

Components and actor spawning, physics and collision, navigation, animation, widgets, input, timelines, event dispatchers and interfaces, macros, replication, Gameplay Ability System, materials, Niagara, native StateTree hierarchy, native EQS, Verse and your own C++ nodes.

When a run reaches something unsupported it stops and the scenario is reported as **unsupported**. It never passes silently.
