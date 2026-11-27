---
title: Installation
head:
  - tag: title
    content: "Install HeadlessOS on Windows, macOS and Linux"
description: Install HeadlessOS on macOS or Windows with one command, or download it for Windows, macOS or Linux. Get past first-launch warnings, run it from source, and update or uninstall it.
---

HeadlessOS runs on your computer, not on your server. You can install the desktop app, or run it from source in a browser. Your server needs nothing beyond SSH, though some apps use tools you may already have. See [what your server needs](/docs/connect-a-server#what-your-server-needs).

## Install with one command

One command downloads the latest release, checks it against the release's SHA-256 sums (and GitHub's attestation, if the [GitHub CLI](https://cli.github.com) is signed in), installs HeadlessOS for your account and opens it. It needs no administrator rights. Files fetched this way aren't marked as downloaded from the internet, so neither macOS nor Windows shows a first-launch warning.

On a Mac, in Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/abhee235/headlessos/main/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/abhee235/headlessos/main/install.ps1 | iex
```

To read a script before you run it: [install.sh](https://github.com/abhee235/headlessos/blob/main/install.sh) for macOS, [install.ps1](https://github.com/abhee235/headlessos/blob/main/install.ps1) for Windows. Each stops if a check fails, and never touches your saved servers or settings.

- **On a Mac,** it replaces the copy you already have, or puts HeadlessOS in Applications (your own Applications folder if you can't write to the main one).
- **On Windows,** it runs the release's installer without questions, for your account only.
- **Quit HeadlessOS first** if it's open. The script stops rather than replace a running copy.

Run the same command again to update. If you already have the latest version, it says so and stops. On Linux, [download the AppImage or the `.deb`](#download-the-desktop-app).

## Download the desktop app

Get the latest version from the [download page](/download). These are the files for version 0.3.4:

| System | File | Notes |
| --- | --- | --- |
| Windows | `HeadlessOS.Setup.0.3.4.exe` | Installer |
| Windows | `HeadlessOS.0.3.4.exe` | Portable, no install needed |
| macOS | `HeadlessOS-0.3.4-universal.dmg` | Apple silicon and Intel |
| macOS | `HeadlessOS-0.3.4-universal-mac.zip` | Apple silicon and Intel |
| Linux | `HeadlessOS-0.3.4.AppImage` | Most distributions |
| Linux | `headlessos-desktop_0.3.4_amd64.deb` | Debian and Ubuntu |

You need 64-bit Windows 10 or 11, macOS 11 or later, or a 64-bit Linux desktop.

The builds aren't signed by Microsoft or Apple, so Windows and macOS warn you the first time you open a download. The [one command](#install-with-one-command) skips this. Download them only from the download page or the project's [GitHub releases](https://github.com/abhee235/headlessos/releases). Each release lists the SHA-256 of every file in `SHA256SUMS`.

### Install on Windows

1. Run the installer, or run the portable `.exe`.
2. If SmartScreen shows "Windows protected your PC", choose **More info**, then **Run anyway**.

### Install on macOS

1. Open the `.dmg` and drag HeadlessOS to Applications, or unzip the `.zip` and move the app there.
2. Open the app once. macOS blocks it.
3. Go to **System Settings → Privacy & Security** and choose **Open Anyway**.

If macOS says the app is damaged, run this in Terminal and open it again:

```bash
xattr -cr /Applications/HeadlessOS.app
```

HeadlessOS keeps the key to your saved logins in the macOS Keychain, so other apps can't read it. When macOS asks, enter your Mac password and click **Always Allow**. The app isn't signed by Apple yet, so this can happen again after each update or reinstall. If any other app asks for "HeadlessOS Safe Storage", click **Deny**.

To reach a device on your local network, such as a Raspberry Pi, click **Allow** when macOS asks to let HeadlessOS find devices on your local network. macOS can ask again after an update. See [local network access](/docs/troubleshooting#local-network-access-on-macos) if it still can't connect.

### Install on Linux

Make the AppImage executable and run it:

```bash
chmod +x HeadlessOS-0.3.4.AppImage
./HeadlessOS-0.3.4.AppImage
```

Or install the `.deb` with your package manager:

```bash
sudo apt install ./headlessos-desktop_0.3.4_amd64.deb
```

## Run from source

This runs the same app in your browser at localhost. You need Git, Node.js 20 or later and npm 9 or later.

```bash
git clone https://github.com/abhee235/headlessos.git
cd headlessos
npm install
cp .env.example .env
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). `npm run dev` starts the backend on port 3001 and the web app on port 3000.

- **Clone with Git.** Don't use a ZIP download: `npm install` runs a `git config` step that needs a Git checkout.
- **Keep the `.env` file.** `npm run dev` won't start without it. It lives in the repository root. In Windows Command Prompt, use `copy .env.example .env`.
- **An API key is optional.** You can leave the placeholder in `.env` and add a key later in **Settings → AI / LLM**.
- **Logs go to your terminal.** The browser version has no log file and no **Open log** button.

## Build the desktop app yourself

From the repository root:

```bash
npm install
npm run build --workspace=shared
npm run build:dist:win
```

Use `build:dist:mac` or `build:dist:linux` for the other systems. The files appear in `electron/dist/`.

## Update HeadlessOS

The app doesn't update itself. If you installed it with the [one command](#install-with-one-command), run it again. Otherwise, download the new version from the [download page](/download) and install it over the old one, or replace the portable file or AppImage. Your saved servers stay, because they're kept in your home folder, not with the app.

The [changelog](/docs/changelog) lists what changed in each version.

## Uninstall HeadlessOS

| System | How |
| --- | --- |
| Windows | Remove it in Windows Settings, or delete the portable `.exe` |
| macOS | Delete HeadlessOS from Applications |
| Linux | Delete the AppImage, or run `sudo apt remove headlessos-desktop` |

Uninstalling leaves your data in `~/.headlessos/`, which is `C:\Users\<you>\.headlessos` on Windows. Delete that folder to remove your saved servers, passwords, API keys, traces and logs. Your servers aren't affected.
