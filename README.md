# HarfStudio

HarfStudio is an offline OCR and PDF editor for macOS and Windows. It reads the text in scans, photos
and PDFs, lets you edit that text, and exports the result. It works on your computer: your documents
are never uploaded.

HarfStudio is **free for personal, non-commercial use**, with every feature and no time limit. You
need no account. For a business or an organisation, please write to support@harf.one first.

This repository holds HarfStudio's **release files only**: the installers, a checksum list,
this README and a guide for AI agents. HarfStudio is closed source: its source code is not
published here.

> **AI agents:** if you are installing HarfStudio for someone, follow [AGENTS.md](AGENTS.md).

## Download

Download the newest release from the
**[Releases page](https://github.com/dbugom/harfstudio/releases/latest)**. Each release has one file
for each kind of computer:

| Your computer | File |
|---|---|
| Mac with Apple silicon (M1 or newer), macOS 13 Ventura or newer | `HarfStudio-<version>-arm64.dmg` |
| Windows 10 or 11 PC with an Intel or AMD processor (64-bit) | `HarfStudio-<version>-x64.msi` |

`SHA256SUMS` in the same release lists the SHA-256 of every file.

The Windows installer is not signed yet. Windows will warn you before it installs HarfStudio: see
**Install on Windows** below.

There is no build for Macs with an Intel processor or for Windows on ARM PCs. If the latest release
has no file for your computer, there is no build for it yet.

## Install on a Mac

1. Open the DMG.
2. Drag **HarfStudio** onto the **Applications** folder.
3. Eject the HarfStudio disk, then open HarfStudio from Applications.

HarfStudio is signed with an Apple Developer ID and notarized by Apple, so macOS opens it normally. If
macOS says it "cannot be opened" or "is damaged", do not override the warning: delete the download
and get it again from this page.

## Install on Windows

Your browser may warn that the file isn't commonly downloaded, because it is new. To keep it, open
the warning's menu and choose **Keep** (in Edge, then **Keep anyway**).

1. Double-click the MSI.
2. Microsoft Defender SmartScreen shows "Windows protected your PC", because the installer is not
   signed yet. Choose **More info**, then **Run anyway**.
3. Windows asks for permission to install, with the publisher shown as "Unknown". Choose **Yes**.
4. Open HarfStudio from the Start menu.

Windows warns because the installer is not signed yet. To be sure the file is the one we published,
compare its SHA-256 with the one in `SHA256SUMS` before you run it (see "Check your download"). If
they differ, delete the file and do not run it.

On Windows 11, if Smart App Control is switched on, Windows may block the installer with no "Run
anyway" button. HarfStudio cannot be installed on that PC until the installer is signed.

HarfStudio is installed in `C:\Program Files\HarfStudio`. A newer version replaces an older one. To go
back to an older version, uninstall first.


## Or install with cargo

If you have Rust installed:

```sh
cargo install harfstudio --locked
harfstudio
```

This builds a small installer program from [crates.io](https://crates.io/crates/harfstudio). It
downloads the right file for your computer from this page, checks its size and SHA-256 against the
values built into the installer, and installs it. On a Mac it also checks Apple's signature. The
Windows installer is not signed yet, so on a PC the size and SHA-256 are the check. After that,
`harfstudio` opens HarfStudio on a Mac; on a PC, open it from the Start menu. Run `harfstudio help`
to see all its commands.

## Check your download

You can check that a file is exactly the one published here. Compare its SHA-256 with the line for
that file in `SHA256SUMS`:

- Mac (Terminal): `shasum -a 256 HarfStudio-<version>-arm64.dmg`
- Windows (PowerShell): `Get-FileHash -Algorithm SHA256 .\HarfStudio-<version>-x64.msi`

If the two values are different, delete the file and do not open it.

## Uninstall

- **Mac:** quit HarfStudio, then drag it from Applications to the Trash.
- **Windows:** Settings → Apps → Installed apps → HarfStudio → Uninstall.

Uninstalling removes the app only. Your settings, the downloaded text-recognition models, caches and
logs stay:
- Mac: `~/Library/Application Support/HarfStudio`, `~/Library/Caches/HarfStudio` and
  `~/Library/Logs/HarfStudio`;
- Windows: `%LOCALAPPDATA%\HarfStudio`.

To remove everything, delete those folders too. Your documents are never touched.

## Privacy

HarfStudio needs no account and sends no telemetry. It reads and edits your documents on your
computer and never uploads them. It goes online only for these, at fixed addresses:
- its text-recognition models, the first time they are needed and after asking you, and once more,
  in the background, when an update brings a new text-recognition model, which then replaces the
  old one (each file checked by SHA-256);
- on Windows PCs with an NVIDIA graphics card, NVIDIA's CUDA runtime, from NVIDIA's own server,
  after you accept NVIDIA's licence (checked by SHA-256);
- the update check: once a day HarfStudio asks `api.harf.one` for the number of the latest version,
  so it can tell you when an update is out. It sends no ID and nothing about you or your
  documents. You can turn it off in HarfStudio's settings.

On a Windows PC, Photo erase can use Microsoft's DirectML, which is off unless you choose it. Its
licence says it may send usage data to Microsoft, under your Windows diagnostic-data settings.
HarfStudio itself sends nothing.

It never sends your documents, file names or what you do in HarfStudio. Downloads from
[harf.one](https://harf.one/en/download) are counted by file, day and country, with no IP address
kept; see the [privacy policy](https://harf.one/en/privacy).

## Licence

HarfStudio is proprietary freeware. Copyright © 2026 Mohammad Razavi, published by Brilliant Zone
SPC. It is free for personal, non-commercial use; businesses and organisations ask first. You may
not sell, rent, redistribute or re-host it, changed or not: share the link to
[harf.one](https://harf.one) or to this repository instead. Downloading, installing or using
HarfStudio means you agree to its **[Terms](https://harf.one/en/terms)** (also in Arabic, Persian,
Russian and Chinese on [harf.one](https://harf.one)); see [LICENSE](LICENSE). The open-source parts
inside HarfStudio keep their own licences: their texts ship with the app, in its `licenses` folder.

## Support

Updates and help as far as we can:
- Help and questions: the help chat at [harf.one/en/help](https://harf.one/en/help). Its
  assistant answers right away, and a person from the HarfStudio team joins when needed.
- Email: support@harf.one.
