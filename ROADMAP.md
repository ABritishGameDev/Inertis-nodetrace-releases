# Roadmap

Plans can change, and nothing here has a promised date. Planned items are **not in the current download**.

## Released, in 1.0-rc19

- Blueprint-style editor with a supported set of nodes
- Recorded runs with step forwards and backwards, breakpoints and a variable watch
- Test Lab with saved scenarios, expected results and boundary probes
- Branch coverage, run history and before-and-after repair checks
- Diagnostics for missing connections, missing data and unreachable nodes
- Behaviour Tree and flat state graph simulation
- Feature Designer and Blueprint Architect built-in patterns

## Experimental, in 1.0-rc19

- Unreal Bridge and its C++ plugin source (not yet compiled or tested by us)
- Local AI model support

## Being worked on

These come first because people told us it was not clear what NodeTrace does or how it differs from testing in the engine.

- **Scenario Comparison**: put scenarios side by side, see where the paths split and which variables differ
- **Clearer playback**: numbered steps, dimmed unused paths, playback speed and conditional breakpoints
- **Variable inspector**: first, previous and final value, change history, and which node made each change
- **Example library**: ten small gameplay systems with scenarios, some with a broken version to fix
- A friendlier first screen with a guided tour

## Later

- More diagnostics, with a plain explanation and a suggested fix for each
- Test groups, comparison with earlier results and shareable reports
- A plugin tested against named Unreal Engine versions
- A code-signed installer

## Being researched, not promised

- A form of the logic that does not depend on one scripting language

Have an opinion on the order? [Tell us](https://github.com/ABritishGameDev/inertis-nodetrace-releases/issues/new?template=feature-request.yml).
