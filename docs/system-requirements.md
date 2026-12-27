# System requirements

For version 1.0-rc20.

| | Required | Notes |
| --- | --- | --- |
| **Operating system** | Windows 10 or 11, 64-bit | No macOS or Linux version |
| **Download** | 309 MB | One installer file |
| **Installed size** | 33 MB, plus Microsoft WebView2 if Windows does not already have it | Measured on a clean Windows machine |
| **Extra downloads** | None | |
| **Dependencies** | None to install yourself | Microsoft WebView2 is added from the installer if it is missing |
| **Graphics card** | Any | Nothing depends on a particular GPU |
| **Internet** | Only to download and update | |
| **Unreal Engine** | Not needed | Only the optional plugin uses it, with Visual Studio C++ tools |

## Minimum and recommended hardware

We have not measured a minimum yet, so we are not going to make one up. The simulator is light: it steps through logic and does not render a game. NodeTrace has been installed and run on Windows build machines with 4 processor threads and 16 GB of memory.

## Optional local AI

Running a local AI model needs much more memory, depending on the model you pick. NodeTrace detects your hardware and shows a suggested limit under **Recovery & Support**.
