# Frequently asked questions

## About NodeTrace

**What is it for?** Designing and testing the rules of a game system before, or alongside, building it in Unreal Engine.

**How is it different from testing in the engine?** It remembers your test cases and runs them all at once, without the editor or a level. The engine is still where you test the real thing. There is a [side-by-side comparison](README.md#why-use-nodetrace-alongside-unreal-engine) in the README.

**Do I need Unreal Engine installed?** No.

**Is it made by Epic Games?** No. NodeTrace is independent and is not affiliated with or endorsed by Epic Games.

## Cost

**Is it free?** Yes. There is no account, trial, subscription or locked feature. Donations on [Ko-fi](https://ko-fi.com/inertisstudios) are optional.

**Can I use it on a commercial game?** The app is free to use. See [LICENSE.md](LICENSE.md) for what has and has not been published about the licence.

## Unreal projects

**Can I open my .uasset files?** No. NodeTrace does not read `.uasset` files directly. The optional plugin writes a snapshot from inside the editor, which NodeTrace can import. The plugin is source code that you compile, and we have not yet tested it against a specific engine version.

**Can it change my project?** NodeTrace itself never writes to your assets. The plugin has an experimental command that creates *new* assets from a plan you export. Try it only on a copy of your project.

**Which nodes work?** See [Compatibility](docs/compatibility.md).

**Will it support Verse, or whatever replaces Blueprints?** Nothing is promised. NodeTrace concentrates on Blueprint-style logic today. We are interested in making the underlying logic format less tied to one language, but that is research, not a feature.

## AI features

**Does it need AI?** No. Everything on the front page works without it.

**What are the AI features?** Feature Designer and Blueprint Architect include fixed built-in patterns that need no AI. They can also use a model that you have installed on your own computer. That part is experimental and has had little testing with real models.

## Safety

**Why does Windows warn me?** The installer is not code-signed yet. See [INSTALLATION.md](INSTALLATION.md).

**Does it send my work anywhere?** No. See [PRIVACY.md](PRIVACY.md).
