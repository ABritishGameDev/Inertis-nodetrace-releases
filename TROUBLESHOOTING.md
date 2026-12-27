# Troubleshooting

## Windows says "Windows protected your PC"

The installer is not code-signed yet. If you downloaded it from this repository, choose **More info**, then **Run anyway**. You can [check the SHA-256](INSTALLATION.md#check-the-download) first. Do not turn off SmartScreen or your antivirus.

## The installer stops while adding WebView2

NodeTrace draws its window with Microsoft Edge WebView2, and the installer includes a copy. If that step fails, restart Windows and run the installer again. If it still fails, note the error code shown and [report it](https://github.com/ABritishGameDev/inertis-nodetrace-releases/issues/new?template=bug-report.yml).

## NodeTrace opens to a blank window, or does not open

1. Close NodeTrace, wait a few seconds and open it again.
2. Restart Windows if you have just installed it.
3. Open the Start menu shortcut **NodeTrace logs** and look at the newest file. Remove anything private, then attach the relevant lines to a [bug report](https://github.com/ABritishGameDev/inertis-nodetrace-releases/issues/new?template=bug-report.yml).

## My project disappeared after an import

Importing a project replaces the open workspace. Open **Recovery & Support > Workspace revisions** to export or restore an earlier version.

## A scenario says "unsupported" or "no checks"

- **Unsupported**: the run reached a node NodeTrace cannot simulate. See [Compatibility](docs/compatibility.md).
- **No checks**: the test has no expected result, so there is nothing to pass or fail. Fill in **Should end as** for at least one value.

## I cannot edit a graph

Graphs imported from Unreal are read-only on purpose. Build a new graph in NodeTrace to make changes.

## The result differs from Unreal

NodeTrace is a simulator with a limited set of nodes. Unreal is right. If a *supported* node behaves differently, please [report it](https://github.com/ABritishGameDev/inertis-nodetrace-releases/issues/new?template=bug-report.yml) with a small example.

## The desktop icon looks old

Windows sometimes keeps an old icon after an update. Restarting Windows normally refreshes it.
