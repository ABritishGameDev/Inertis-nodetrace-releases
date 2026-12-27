# Changelog

Installers for each version are on the [Releases page](https://github.com/ABritishGameDev/inertis-nodetrace-releases/releases). All versions so far are pre-releases.

## 1.0-rc20 (27 December 2026)

**New**
- **Compare Scenarios.** Run up to twelve situations side by side, or test two versions of a graph against each other. NodeTrace names the first node where they part. A member of r/UnrealEngine5 asked how it compares to A/B testing in the engine, and this is the answer.
- **Examples.** Ten small graphs with scenarios and explanations. Six have a broken copy to fix.
- **Diagnostics** page with plain explanations, suggested fixes and a link to each node.
- **Replay.** Follow a run along its numbered route at the speed you choose. Breakpoints can have a condition.
- **What works with Unreal Engine** list, with the share of your own graph that can run in NodeTrace.

**Improved**
- **Test Lab** uses a form instead of JSON. It has groups, history and reports in Markdown, CSV, JSON and JUnit.
- **Variable Watch** shows the first, previous and current value, every change, and which nodes read or set it.

**Fixed**
- A test that uses something the simulator cannot do is reported as unsupported, never as failed or passed.

## 1.0-rc19 (22 December 2026)

**New**
- Left-hand navigation that groups every workspace, and a drawer on smaller windows.
- **Ctrl+K** search across workspaces, actions and help.
- **Settings** for interface size, reduced motion, navigation and an optional weekly update check.
- Notification history, so messages are not lost when they fade.
- Hardware detection, with safe limits chosen for optional local AI.
- An optional **Donate to Inertis** link.

**Improved**
- Fonts are included, so text looks the same offline.
- The installer refreshes the Windows icon cache.
- Update files made for other products are refused.

**Fixed**
- Example and documentation text replaced with neutral content.

## 1.0-rc18 (19 December 2026, withdrawn)

- First public release, with updates from inside the app, Help & About, and the current icon.
- Withdrawn on 22 December 2026 and replaced by 1.0-rc19.
