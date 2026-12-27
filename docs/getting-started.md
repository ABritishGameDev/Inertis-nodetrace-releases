# Getting started

This takes about five minutes. You will open an example, find a real logic mistake with a test, and see why it happens.

## 1. Open the example

1. [Install NodeTrace](../INSTALLATION.md) and start it.
2. Open [`crafting-bug.json`](../examples/crafting-bug.json) and use the download button to save it.
3. Choose **Import project** at the top right and pick the file.

> Importing replaces the open workspace. If you already have work in NodeTrace, choose **Export JSON** first.

The project has two graphs: a first draft of a crafting system, and a fixed version.

## 2. Run the tests

Open **Test Lab** from the left and press **Run suite**.

<img src="../assets/screenshots/05-test-scenarios.png" alt="Test Lab results with scenario B marked failed" width="100%">

Seven scenarios pass. **"B: 2 ingots, inventory full (first draft)"** fails. The player has exactly the two ingots needed, and using them would free a slot, so the sword should be crafted. The draft says no.

## 3. See why

1. Select **BP_Workbench / CraftSword (first draft)** in the Project Explorer and open the **Blueprint Editor**.
2. Under **Simulation settings**, set **Input overrides** to `{"IronIngots": 2, "FreeSlots": 0}`.
3. Press **Play**. The wires show the path that was taken.
4. Use the step buttons beside **Play** to move through the run. The highlighted node, the log and the values move together.

The draft asks "is a slot free?" before the ingots are used up, so it never finds out that a slot was about to open.

## 4. Look at the fix

Open **BP_Workbench / CraftSword**, the fixed version, and run it with the same inputs. It uses the ingots, frees the slot, then checks for room.

<img src="../assets/screenshots/01-main-workspace.png" alt="The fixed crafting graph after a successful run" width="100%">

## 5. Add a case of your own

In **Test Lab**, copy one of the scenarios, change its name and inputs, and set what you expect:

```json
{
  "name": "E: 4 ingots, inventory full",
  "asset": "craft",
  "inputs": { "IronIngots": 4, "FreeSlots": 0 },
  "expect": [
    { "field": "result", "value": false },
    { "key": "IronIngots", "value": 4 }
  ]
}
```

Choose **Save scenarios**, then **Run suite**.

## Useful keys

| Key | Does |
| --- | --- |
| Ctrl+K | Search every workspace, action and guide |
| F7 | Check the graph for problems |
| F | Fit the graph to the window |
| B or F9 | Add or remove a breakpoint |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Right-click the canvas | Add a node |

Next: [Features](features.md) · [More examples](examples.md) · [What simulation cannot tell you](known-limitations.md)
