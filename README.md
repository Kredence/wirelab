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

## Raspberry Pi and Linux, with Docker

For a Raspberry Pi with a 64-bit system, or any other 64-bit Linux computer. In a new folder:

```sh
curl -O https://raw.githubusercontent.com/Kredence/wirelab/main/docker-compose.yml
docker compose up -d
```

Then open `http://<that computer's address>:8088`, and turn on login under **Settings → Access**. Until you do, anyone on your network can open WireLab and change it.

- **Your data** is in the `data` folder next to `docker-compose.yml`.
- **To update:** `docker compose pull`, then `docker compose up -d`. That brings fixes for the version you have. To move to a newer one, first change the `0.39` in `docker-compose.yml` to its number.
- **It keeps restarting?** Another program is probably using port 8088. In `docker-compose.yml`, remove the `#` in front of `WIRELAB_LISTEN`, run `docker compose up -d` again, and use port 8090.
- **Moving from Windows?** Download a backup there (**Settings → Backup**), then restore it on the new one. Your targets and history come along.

The image is [`ghcr.io/kredence/wirelab`](https://github.com/users/Kredence/packages/container/package/wirelab).

## How to use it

The [WireLab guide](https://sketchylab.com/docs/wirelab/) covers setup, reading the graphs, alerts, and building a report for your provider.

## Speed tests

The **Speed** page measures download, upload, ping and packet loss, against Cloudflare's nearest server or a [LibreSpeed](https://github.com/librespeed/speedtest) server of your own. Run a test by hand or on a schedule, then compare tests, weeks or months.

- Nothing runs until you press **Run a test** or set a schedule.
- A test fills your line for a few seconds and uses roughly 100 MB on a 100 Mbps line, 700 MB on a gigabit one. You can set a limit under **Schedule and settings**.
- WireLab can alert you when your speed is far below usual, or below what you pay for.
- The report for your provider puts what you pay for next to what you get, with dates and times.

## Several locations on one dashboard

Run WireLab at every place you look after, and let them report to one of them. Its dashboard shows how each place is doing, and compares targets that several places watch, so you can tell whether trouble is at one place or everywhere.

1. On the main WireLab, add a location under **Settings → Locations**. You get a code.
2. On the other one, go to **Settings → Locations → Report to another WireLab** and paste the code.

- The other WireLabs call the main one, so only the main one has to be reachable. Between two networks, use a VPN or an address with https.
- Each one keeps watching when the connection between them is down, and sends what was missed afterwards.
- Both need version 0.39 or newer.

## Updates and backups

- **New versions:** WireLab asks GitHub every 4 hours whether there's a newer one and tells you at the top of the page. On Windows, **Update now** downloads it, checks it and restarts into it. In Docker, it shows the commands to run. You can turn the regular check off in **Settings → About**.
- **Backups:** it saves a compressed copy every night and keeps the last 7, in a folder you choose (**Settings → Backup**).

## Found a bug, or want a feature?

[Open an issue](https://github.com/Kredence/wirelab/issues). Please include your WireLab version, which is in Settings → About. Issues are public, so leave out passwords, account numbers and anything else you wouldn't want seen.

## About this repository

This is where WireLab is released. It holds the downloads and the issue list, not the source code.

Created by Kredence. See more at [SketchyLab](https://sketchylab.com) and [Kredence.net](https://kredence.net).
