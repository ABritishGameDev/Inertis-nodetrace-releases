# Examples

## In the app

Open **Examples** in NodeTrace. There are ten, from a locked door to a shop, and six have a broken copy to practise on. Adding one never touches your own graphs. **Reset to original** puts an example back to how it was.

## Larger projects

Three bigger projects are in the [`examples`](../examples) folder. They were checked with 1.0-rc20.

| File | Shows | Result when you run the tests |
| --- | --- | --- |
| [`medieval-workshop.json`](../examples/medieval-workshop.json) | Crafting, a locked door and key, a blacksmith's daily routine, and a quest | All 9 scenarios pass |
| [`crafting-bug.json`](../examples/crafting-bug.json) | A first draft with a mistake, next to the fixed version | 7 pass, 1 fails **on purpose** |
| [`shop-diagnostics.json`](../examples/shop-diagnostics.json) | A shop graph with missing connections and an unreachable node | Fails **on purpose**. Press **Compile / Validate** to see why |

## Open an example

1. Open the file on GitHub and use the download button.
2. In NodeTrace choose **Import project** and pick the file.

Importing replaces the open workspace, so choose **Export JSON** first if you have work to keep. To put an example back to how it was, import the file again.

## What is inside

**Craft a sword.** Costs two ingots and one free slot. Using the last of a stack frees its slot. This is the example in the [README walkthrough](../README.md#walkthrough-can-the-player-craft-a-sword).

**Forge door.** Opens if it is unlocked, or if the player has the key. Try the input `{"HasForgeKey": true}`.

<img src="../assets/screenshots/03-door-and-key.png" alt="The locked door graph after a run with the key" width="100%">

**Blacksmith.** A Behaviour Tree that closes at night, serves a nearby customer, lights the forge or works the anvil, in that order. Set `HourOfDay` to 21 to send the smith home.

**Commission quest.** A state graph that pays 50 when the sword is delivered.

## The built-in sample

The installer's **Complete** option also adds a combat AI sample. Choose **Load demo workspace** in the app to open it.
