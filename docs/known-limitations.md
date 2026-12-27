# Known limitations

For version 1.0-rc19, a release candidate in public preview.

## Accuracy

- NodeTrace has its own simulator. It is **not** the Unreal runtime, and results are not proof of how the engine behaves.
- Number precision, integer division, object references and delay timing can differ from Unreal.
- Behaviour Trees run on fixed ticks. Unreal's event-driven aborts and service timing are not reproduced.
- State graphs are flat. They are not Unreal's StateTree.
- Movement, sight, range and combat in the AI simulation are simplified stand-ins.

Check anything important in Unreal Engine before you rely on it.

## The app

- Scenarios are edited as JSON.
- There is no side-by-side scenario comparison yet. It is [being worked on](../ROADMAP.md).
- Long values can be cut short on small pins. Select the node to read the full value.
- At some window sizes the page can scroll when you select a log entry far down the list. Scroll back up to see the header.
- Graphs imported from Unreal are read-only.

## Unreal plugin

- Supplied as source. We have not yet compiled it or tested it against a named engine version. Use a copy of your project.

## Testing so far

- Automated tests, plus install, launch and uninstall checks, run on Windows build machines for every version.
- Not yet tested on a wide range of real PCs, with screen readers, or with several monitors at different scales.

## Installer

- Not code-signed yet, so Windows shows an unknown publisher warning.
