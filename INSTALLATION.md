# Installing NodeTrace

Current version: **1.0-rc19** (22 December 2026), Windows 10 or 11, 64-bit.

## Before you start

- Download only from this repository or [the official website](https://inertisstudios.co.uk/software/nodetrace).
- **The installer is not code-signed yet.** Windows SmartScreen may say "Windows protected your PC" and name an unknown publisher. That message means Windows does not recognise the publisher. It does not mean malware was found.
- Leave your antivirus and Windows security switched on. If a security tool blocks the file, do not work around it: [tell us](https://github.com/ABritishGameDev/inertis-nodetrace-releases/issues/new?template=bug-report.yml) which tool and what it said.

You need about 1 GB of free space for the installer and the program. Unreal Engine is not required.

## Install

1. Download [`NodeTrace_Setup.exe`](https://github.com/ABritishGameDev/inertis-nodetrace-releases/releases/download/v1.0-rc19/NodeTrace_Setup.exe).
2. Check the file if you like (see below).
3. Run it. If SmartScreen appears and you downloaded the file from this page, choose **More info**, then **Run anyway**.
4. Choose where to install it and which parts you want. **Complete** adds the example projects, offline manuals and the Unreal plugin source. **Core editor only** is enough for everything except the plugin.
5. Finish and open NodeTrace from the Start menu.

If the Microsoft WebView2 runtime is missing, the installer adds it from its own copy. No separate download is needed.

## Check the download

The published SHA-256 of `NodeTrace_Setup.exe` is:

```
36e506a56b7adf85ceff7e83638c1d325da65bb10dcc3f2752618ace455f5503
```

In PowerShell, in the folder that holds the download:

```powershell
Get-FileHash .\NodeTrace_Setup.exe -Algorithm SHA256
```

The two values must match (upper or lower case does not matter). The same value is in `NodeTrace_Setup.exe.sha256` on the [release page](https://github.com/ABritishGameDev/inertis-nodetrace-releases/releases/tag/v1.0-rc19). A matching checksum proves you have the file we published. It is not a substitute for a code signature.

## Update

Inside NodeTrace, open **Recovery & Support**, then **Updates**. Choose the **Release candidates** channel and select **Check for updates**. NodeTrace backs up your workspace, downloads the new installer and checks its SHA-256 before running it.

You can also download a newer installer from this page and run it over the old version. Your workspace is kept.

## Uninstall

Use **Settings > Apps > Installed apps** in Windows. Your workspace, backups and logs stay in `%LOCALAPPDATA%\NodeTrace`. Delete that folder yourself if you want them gone. It contains your projects, so export anything you need first.

Having trouble? See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
