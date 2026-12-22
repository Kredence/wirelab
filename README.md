# WireLab

WireLab watches your internet connection and shows where trouble starts: your own network, your provider, or the site you're trying to reach.

![The WireLab dashboard, with six targets in two groups. Five are good and one is losing replies.](dashboard.png)

## Download

**[Download wirelab.exe](https://github.com/Kredence/wirelab/releases/latest/download/wirelab.exe)** for Windows, 64-bit. Older versions and release notes are on the [releases page](https://github.com/Kredence/wirelab/releases).

There's nothing to install. Put the file where you want it and double-click it.

### If Windows shows a warning

Windows may say "Windows protected your PC", because WireLab is new and isn't signed with a paid certificate yet. If you downloaded it from this page, choose **More info**, then **Run anyway**.

To check that your copy is the original, run this in PowerShell from the folder it's in, and compare the result with the SHA-256 in the release notes:

```powershell
Get-FileHash .\wirelab.exe
```

## How to use it

The [WireLab guide](https://sketchylab.com/field-notes/wirelab/) covers setup, reading the graphs, alerts, and building a report for your provider.

## Found a bug, or want a feature?

[Open an issue](https://github.com/Kredence/wirelab/issues). Please include your WireLab version, which is in Settings → About. Issues are public, so leave out passwords, account numbers and anything else you wouldn't want seen.

## About this repository

This is where WireLab is released. It holds the downloads and the issue list, not the source code.

Created by Kredence. See more at [SketchyLab](https://sketchylab.com) and [Kredence.net](https://kredence.net).
