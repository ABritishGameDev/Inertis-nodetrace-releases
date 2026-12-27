# Getting started

This takes about five minutes. You will open an example, compare four situations, and find a real logic mistake.

## 1. Open the example

1. [Install NodeTrace](../INSTALLATION.md) and start it.
2. Open **Examples** from the left and choose **Crafting and resources**.

<img src="../assets/screenshots/15-examples.png" alt="The example library, with a description, instructions and a broken copy for each graph" width="100%">

A sword costs two iron ingots and needs a free slot. Using up the ingots frees theirs. Examples are added beside your own graphs and never replace them.

## 2. Compare the situations

Press **Compare its scenarios**. Each column is one situation, with its starting values and its result.

<img src="../assets/screenshots/16-compare-scenarios.png" alt="Compare scenarios showing several situations side by side, with the first difference marked on the graph" width="100%">

The picture above is the damage example. The outlined node is the first place where the two runs part. Select any node to open it in the editor.

## 3. Find the mistake

Go back to **Examples** and press **Compare with the broken copy**. The same situations now run through both versions, and NodeTrace shows which ones no longer agree. **Show me how to find it** gives a hint.

## 4. Watch a run

Open the graph, press **Play**, then use the step buttons or **Replay**. The route is numbered, unused paths are dimmed, and **Variable Watch** shows every change.

<img src="../assets/screenshots/01-main-workspace.png" alt="The crafting graph partway through a run, with the active branch highlighted" width="100%">

## 5. Keep a test

Open **Test Lab** and choose **New test**. Pick the graph, fill in **Starts as** and **Should end as**, and press **Run all tests**. Run them again whenever you change something. A test that used to pass is marked.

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
