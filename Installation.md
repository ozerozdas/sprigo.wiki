# Installation

## macOS

With [Homebrew](https://brew.sh):

```bash
brew install --cask ozerozdas/tap/sprigo
```

Without Homebrew:

```bash
curl -fsSL https://raw.githubusercontent.com/ozerozdas/sprigo/master/install.sh | sh
```

Both install the latest release and clear the macOS quarantine flag for you.

### Installing the `.dmg` by hand

The app isn't notarized yet, so macOS blocks it the first time ("Sprigo is damaged" or "can't be opened"). Remove the quarantine flag once:

```bash
xattr -dr com.apple.quarantine /Applications/Sprigo.app
```

Both Apple silicon and Intel builds are on the [Releases](https://github.com/ozerozdas/sprigo/releases/latest) page. macOS 11 or later is required.

## Windows

Download the installer (`.msi` or `-setup.exe`) for x64 or ARM from [Releases](https://github.com/ozerozdas/sprigo/releases/latest) and run it. If SmartScreen warns about an unknown publisher, choose **More info → Run anyway**.

## Linux

The install script works on x86_64 and 64-bit ARM (aarch64):

```bash
curl -fsSL https://raw.githubusercontent.com/ozerozdas/sprigo/master/install.sh | sh
```

`.deb`, `.rpm` and AppImage packages are also on [Releases](https://github.com/ozerozdas/sprigo/releases/latest).

## Updates

Sprigo updates itself. It checks GitHub for new versions, and you can check by hand in **Settings → Profile**, next to the version. The update installs after a restart.

## Next step

Set up an AI model: [[AI Model Setup]].
