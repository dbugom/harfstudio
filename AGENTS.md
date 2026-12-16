# Installing HarfStudio: a guide for AI agents

This guide is for an AI agent (Claude Code, Codex, Cursor or similar) that installs, updates or
removes HarfStudio on a user's computer. HarfStudio is an offline OCR and PDF editor for macOS and
Windows. This repository, `https://github.com/dbugom/harfstudio`, holds its release files.
The raw text of this guide is at
`https://raw.githubusercontent.com/dbugom/harfstudio/main/AGENTS.md`.

Follow the steps in order. Each step says what to check and when to stop.

## Rules

1. **Download from two places only:** this repository's releases
   (`https://github.com/dbugom/harfstudio/releases/...`; the redirect to GitHub's own download host is
   normal), and the `harfstudio` crate on crates.io. Never use a mirror, another repository, a
   file-sharing link or a file someone sends.
2. **Check every file before you open or run it:** its SHA-256 and its operating-system signature,
   as shown below. HarfStudio's Windows installer is not signed yet. Until it is, the Windows check
   is that its SHA-256 matches the release's `SHA256SUMS` and that Windows reports it as not signed
   (`NotSigned`); any other answer stops, a signed file too. If a check fails, the scripts below
   delete what they downloaded and stop. Tell the user which check failed. Do not try another
   source, and do not change the check.
3. **Never weaken the computer's security.** Do not disable Gatekeeper (`spctl --master-disable`),
   remove quarantine attributes (`xattr -d com.apple.quarantine`), turn off SmartScreen or
   Defender, add certificates to a trust store or change the PowerShell execution policy. Do not use
   `sudo` or an elevated shell unless the user asks for it.
4. **The user answers security prompts.** Windows asks for permission to install (UAC), and may show
   a SmartScreen warning. While the Windows installer is not signed yet, the permission prompt shows
   the publisher as "Unknown". Tell the user what will appear and let them answer it. Never click
   through a security prompt for them.
5. **Ask before you change an installed HarfStudio.** Before you install, update or uninstall, tell
   the user what you will do and where, and wait for their yes. HarfStudio must not be running.
6. **Leave the user's data alone.** HarfStudio keeps settings, models, caches and logs in
   `~/Library/Application Support/HarfStudio`, `~/Library/Caches/HarfStudio` and
   `~/Library/Logs/HarfStudio` (Mac), or `%LOCALAPPDATA%\HarfStudio` (Windows). Do not read, move or
   delete them unless the user asks. Never upload the user's documents anywhere. HarfStudio needs
   no account: it is free for personal, non-commercial use, and a business or an organisation asks
   support@harf.one first (see `LICENSE`). Do not pass copies of the installers on to others: point
   them to this repository or to `https://harf.one` instead.

## Step 1: identify the computer

**Mac** (Terminal):

```sh
sysctl -n hw.optional.arm64     # 1 = Apple silicon (also under Rosetta). Anything else: stop.
sw_vers -productVersion         # must be 13.0 or newer
```

**Windows** (PowerShell):

```powershell
# The PC's own processor, even from an emulated shell. Only AMD64 has a build: anything else, stop.
(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment').PROCESSOR_ARCHITECTURE
# Must be 10.0.17134 or newer (Windows 10 version 1803 or later, or Windows 11).
[System.Environment]::OSVersion.Version
```

| Result | File in the release |
|---|---|
| Mac, `1`, macOS 13 or newer | `HarfStudio-<version>-arm64.dmg` |
| Windows, `AMD64` | `HarfStudio-<version>-x64.msi` |
Stop and tell the user when there is no matching file: an Intel Mac, macOS older than 13, a Windows
on ARM PC (`ARM64`), 32-bit Windows, or a release without a file for this computer.

## Step 2: choose a route

- **Route A, `cargo install`:** use it when `cargo --version` works and shows Rust 1.89 or newer. On
  Windows, building also needs Microsoft's C++ build tools (the MSVC linker). This route is the
  strongest: the expected size and SHA-256 of each file are fixed inside the installer crate, which
  crates.io never changes once published.
- **Route B, direct download:** use it in every other case. Do not install Rust only for this unless
  the user wants it.

## Route A: `cargo install`

```sh
cargo install harfstudio --locked
harfstudio status              # the release this installer pins, and what is installed now
harfstudio install --dry-run   # what it would do; nothing is downloaded or changed
```

If `harfstudio status` says there is no build for this computer, stop and tell the user. Otherwise,
tell the user what the dry run printed, and after their yes:

```sh
harfstudio install             # download, check, install
harfstudio                     # open HarfStudio
```

The installer checks the size, the SHA-256 and the operating system's signature by itself, and stops
with a message that names the failed check. On Windows, Windows Installer opens its own window and
the user answers the permission prompt. While the Windows installer is not signed yet, the installer
takes it only when Windows reports it as not signed, after its size and SHA-256 matched, and
`harfstudio` does not open the installed app: tell the user to open it from the Start menu. Other
commands:

| Command | What it does |
|---|---|
| `harfstudio update` | installs this installer's release when the installed HarfStudio is older |
| `harfstudio uninstall` | removes the app; the user's settings, models and documents stay |
| `harfstudio download <folder>` | downloads and checks the file only (for a computer without internet) |
| `harfstudio install --from <folder>` | installs from a file that `download` saved, checked the same way |
| `--dir <folder>` | installs somewhere else (Windows: a full path such as `D:\Apps`) |

To get a newer HarfStudio, first update the installer itself: `cargo install harfstudio --locked`,
then `harfstudio update`.

## Route B on a Mac

**1. Download and check.** Run this as one script (for example with `sh`), because the later lines
need its variables. It downloads into a new private temp folder and checks, in this order: the
SHA-256, the DMG's own signature and notarization (before the DMG is opened), then the app inside.
If a check fails, it deletes what it downloaded and its folder, and stops.

```sh
set -eu
REPO=https://github.com/dbugom/harfstudio
DMG_REQ='=anchor apple generic and certificate 1[field.1.2.840.113635.100.6.2.6] exists and certificate leaf[field.1.2.840.113635.100.6.1.13] exists and certificate leaf[subject.OU] = "CB37DVZ572"'
REQ='=anchor apple generic and identifier "com.dbugom.harfstudio" and certificate 1[field.1.2.840.113635.100.6.2.6] exists and certificate leaf[field.1.2.840.113635.100.6.1.13] exists and certificate leaf[subject.OU] = "CB37DVZ572"'
V=$(curl --disable -fsSL --proto '=https' https://api.github.com/repos/dbugom/harfstudio/releases/latest \
  | sed -n 's/.*"tag_name": *"v\([^"]*\)".*/\1/p' | head -n 1)
[ -n "$V" ] || { echo "could not read the latest version"; exit 1; }
F="HarfStudio-$V-arm64.dmg"
TMPBASE="${TMPDIR:-/tmp}"
D=$(mktemp -d "${TMPBASE%/}/harfstudio.XXXXXXXX")
M="$D/mnt"
fail() { echo "$1"; rm -f "$D/$F" "$D/SHA256SUMS"; rmdir "$M" 2>/dev/null || true; rmdir "$D"; exit 1; }
echo "version $V, folder $D"
curl --disable -fsSL --proto '=https' --proto-redir '=https' -o "$D/$F" "$REPO/releases/download/v$V/$F" || fail "DOWNLOAD FAILED: $F"
curl --disable -fsSL --proto '=https' --proto-redir '=https' -o "$D/SHA256SUMS" "$REPO/releases/download/v$V/SHA256SUMS" || fail "DOWNLOAD FAILED: SHA256SUMS"
want=$(awk -v f="$F" '$2 == f || $2 == "*" f { print $1 }' "$D/SHA256SUMS")
got=$(shasum -a 256 "$D/$F" | awk '{ print $1 }')
[ -n "$want" ] && [ "$want" = "$got" ] || fail "SHA-256 MISMATCH: expected '$want', got '$got'"
echo "SHA-256 OK: $got"
codesign --verify -R "$DMG_REQ" "$D/$F" || fail "SIGNATURE CHECK FAILED: the DMG is not signed by HarfStudio's team"
out=$(spctl -a -vv -t open --context context:primary-signature "$D/$F" 2>&1) || fail "SIGNATURE CHECK FAILED: Gatekeeper rejects the DMG: $out"
echo "$out"
case "$out" in *"source=Notarized Developer ID"*) ;; *) fail "SIGNATURE CHECK FAILED: the DMG is not notarized" ;; esac
mkdir "$M"
hdiutil attach -nobrowse -readonly -noautoopen -quiet -mountpoint "$M" "$D/$F" || fail "could not open the DMG"
ok=1
codesign --verify --deep --strict -R "$REQ" "$M/HarfStudio.app" || ok=0
out=$(spctl -a -vv -t exec "$M/HarfStudio.app" 2>&1) || ok=0
echo "$out"
case "$out" in *"source=Notarized Developer ID"*) ;; *) ok=0 ;; esac
app_v=$(/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' "$M/HarfStudio.app/Contents/Info.plist" 2>/dev/null || true)
[ "$app_v" = "$V" ] || { echo "the app says version '$app_v', not $V"; ok=0; }
hdiutil detach -quiet "$M" || hdiutil detach -force -quiet "$M"
[ "$ok" = 1 ] || fail "SIGNATURE CHECK FAILED: the app in the DMG"
echo "ALL CHECKS PASSED: $D/$F"
```

What the checks mean: `codesign` confirms that the DMG and the app are whole and signed by Apple's
Developer ID for HarfStudio's team (`CB37DVZ572`), and that the app has HarfStudio's bundle
identifier (`com.dbugom.harfstudio`) and this release's version. `spctl` confirms that Apple
notarized both.

**2. Install, after the user's yes.** Use the version and folder that step 1 printed. Before you
run it:
- if HarfStudio is installed, read its version, and do not replace a newer one:
  `/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' /Applications/HarfStudio.app/Contents/Info.plist`
  (or `~/Applications/HarfStudio.app/...`);
- make sure HarfStudio is not running: `pgrep -f '/HarfStudio.app/Contents/MacOS/'` prints nothing.
  If it prints anything, ask the user to quit HarfStudio.

The script installs next to an existing copy, otherwise in `/Applications` (or `~/Applications` when
`/Applications` is not writable). It replaces an existing copy only when that copy is HarfStudio's
signed release, and moves the old copy to the Trash.

```sh
set -eu
V='<version from step 1>'
D='<folder from step 1>'
DMG_REQ='=anchor apple generic and certificate 1[field.1.2.840.113635.100.6.2.6] exists and certificate leaf[field.1.2.840.113635.100.6.1.13] exists and certificate leaf[subject.OU] = "CB37DVZ572"'
REQ='=anchor apple generic and identifier "com.dbugom.harfstudio" and certificate 1[field.1.2.840.113635.100.6.2.6] exists and certificate leaf[field.1.2.840.113635.100.6.1.13] exists and certificate leaf[subject.OU] = "CB37DVZ572"'
F="HarfStudio-$V-arm64.dmg"
M="$D/mnt"
case "$(basename "$D")" in harfstudio.*) ;; *) echo "$D is not the folder step 1 made"; exit 1 ;; esac
if [ -e /Applications/HarfStudio.app ]; then DEST=/Applications
elif [ -e "$HOME/Applications/HarfStudio.app" ]; then DEST="$HOME/Applications"
elif [ -w /Applications ]; then DEST=/Applications
else DEST="$HOME/Applications"; mkdir -p "$DEST"
fi
if [ -e "$DEST/HarfStudio.app" ] && ! codesign --verify --deep --strict -R "$REQ" "$DEST/HarfStudio.app" 2>/dev/null; then
  echo "$DEST/HarfStudio.app is not HarfStudio's signed release: ask the user what to do with it. Nothing was changed."
  exit 1
fi
codesign --verify -R "$DMG_REQ" "$D/$F"
mkdir -p "$M"
hdiutil attach -nobrowse -readonly -noautoopen -quiet -mountpoint "$M" "$D/$F"
if ! codesign --verify --deep --strict -R "$REQ" "$M/HarfStudio.app"; then
  hdiutil detach -quiet "$M"; echo "SIGNATURE CHECK FAILED: the app in the DMG"; exit 1
fi
if [ -e "$DEST/HarfStudio.app" ]; then
  mv "$DEST/HarfStudio.app" "$HOME/.Trash/HarfStudio-old-$(date +%Y%m%d%H%M%S).app"
fi
ditto "$M/HarfStudio.app" "$DEST/HarfStudio.app"
hdiutil detach -quiet "$M"
codesign --verify --deep --strict -R "$REQ" "$DEST/HarfStudio.app"
rm -f "$D/$F" "$D/SHA256SUMS"
rmdir "$M" "$D"
echo "HarfStudio $V is installed in $DEST"
open "$DEST/HarfStudio.app"
```

If a line fails while the DMG is attached, run `hdiutil detach "$D/mnt"` before you stop.

## Route B on Windows

**How to run these blocks.** Each block is one PowerShell command, wrapped in `& { ... }`, so that a
failed check stops all of it. Run each block as one command in one PowerShell session (5.1 or
newer). Do not save it as a `.ps1` file to run: Windows' default execution policy blocks script
files, and Rule 3 forbids changing it. If your own shell is not PowerShell (for example Git Bash),
pass the block as one command with `-EncodedCommand`, the block's text encoded as UTF-16LE and then
Base64:

```sh
powershell -NoProfile -EncodedCommand "$(printf '%s' "$BLOCK" | iconv -f UTF-8 -t UTF-16LE | base64 | tr -d '\n')"
```

**1. Download and check.** It downloads into a new temp folder and checks, in this order: the
SHA-256, the Authenticode signature, then the MSI's own version and UpgradeCode. If a check fails,
it deletes what it downloaded and its folder, and stops. The signature check depends on one line,
`$expectedSigner`:
- empty (`''`), as now, while HarfStudio has no signed Windows release: Windows must report the MSI
  as `NotSigned`, with no signer certificate. Any other status stops, `Valid` too. The block then
  prints `NOT SIGNED YET`;
- once it names HarfStudio's signing certificate: Windows must report `Valid`, from exactly that
  signer.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $curl = Join-Path $env:SystemRoot 'System32\curl.exe'
  $repo = 'https://github.com/dbugom/harfstudio'
  # The signing certificate's Subject, exactly as Get-AuthenticodeSignature shows it.
  # Empty while there is no signed Windows release: the MSI must then be NotSigned, with no signer.
  $expectedSigner = ''
  $expectedUpgradeCode = '{CADAF83B-0C5F-436C-B994-FC20CFF840FD}'
  $arch = (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment').PROCESSOR_ARCHITECTURE
  $suffix = @{ 'AMD64' = 'x64' }[$arch]
  if (-not $suffix) { throw "There is no HarfStudio build for this PC ($arch)." }
  # curl reports a failure by its exit code only (no -S): on PowerShell 5.1 its error text would stop the block first.
  $json = & $curl --disable -fsL --proto '=https' 'https://api.github.com/repos/dbugom/harfstudio/releases/latest' | Out-String
  if ($LASTEXITCODE -ne 0) { throw "Could not read the latest release (curl exit code $LASTEXITCODE)." }
  $V = (ConvertFrom-Json $json).tag_name.TrimStart('v')
  $F = "HarfStudio-$V-$suffix.msi"
  $D = Join-Path $env:TEMP ('harfstudio-' + [guid]::NewGuid())
  New-Item -ItemType Directory -Path $D | Out-Null
  $msi = Join-Path $D $F
  $sums = Join-Path $D 'SHA256SUMS'
  function Stop-Check([string]$why) {
    Remove-Item -LiteralPath $msi, $sums -Force -ErrorAction SilentlyContinue
    try { [IO.Directory]::Delete($D) } catch { $why += " Could not remove $D : delete it before you go on." }
    throw $why
  }
  function Get-MsiProperty([string]$path, [string[]]$names) {
    $call = [Reflection.BindingFlags]::InvokeMethod
    $wi = New-Object -ComObject WindowsInstaller.Installer
    $db = $wi.GetType().InvokeMember('OpenDatabase', $call, $null, $wi, [object[]]@([string]$path, [int]0))
    $found = @{}
    foreach ($name in $names) {
      $view = $db.GetType().InvokeMember('OpenView', $call, $null, $db, [object[]]@([string]"SELECT Value FROM Property WHERE Property = '$name'"))
      [void]$view.GetType().InvokeMember('Execute', $call, $null, $view, $null)
      $rec = $view.GetType().InvokeMember('Fetch', $call, $null, $view, $null)
      $found[$name] = ''
      if ($null -ne $rec) {
        $found[$name] = [string]$rec.GetType().InvokeMember('StringData', [Reflection.BindingFlags]::GetProperty, $null, $rec, [object[]]@([int]1))
        [void][Runtime.InteropServices.Marshal]::FinalReleaseComObject($rec)
      }
      [void]$view.GetType().InvokeMember('Close', $call, $null, $view, $null)
      [void][Runtime.InteropServices.Marshal]::FinalReleaseComObject($view)
    }
    [void][Runtime.InteropServices.Marshal]::FinalReleaseComObject($db)
    [void][Runtime.InteropServices.Marshal]::FinalReleaseComObject($wi)
    [GC]::Collect(); [GC]::WaitForPendingFinalizers()
    $found
  }
  "version $V, file $msi"
  & $curl --disable -fsL --proto '=https' --proto-redir '=https' -o $msi "$repo/releases/download/v$V/$F"
  if ($LASTEXITCODE -ne 0) { Stop-Check "Downloading $F failed (curl exit code $LASTEXITCODE; does release v$V have a $suffix build?)." }
  & $curl --disable -fsL --proto '=https' --proto-redir '=https' -o $sums "$repo/releases/download/v$V/SHA256SUMS"
  if ($LASTEXITCODE -ne 0) { Stop-Check "Downloading SHA256SUMS failed (curl exit code $LASTEXITCODE)." }
  $want = $null
  foreach ($l in Get-Content -LiteralPath $sums) {
    if ($l -match '^([0-9a-fA-F]{64}) [ *](.+)$' -and $Matches[2] -eq $F) { $want = $Matches[1].ToLower() }
  }
  $got = (Get-FileHash -Algorithm SHA256 -LiteralPath $msi).Hash.ToLower()
  if (-not $want -or $want -ne $got) { Stop-Check "SHA-256 MISMATCH: expected '$want', got '$got'." }
  "SHA-256 OK: $got"
  $s = Get-AuthenticodeSignature -FilePath $msi
  "signature: $($s.Status); signer: $($s.SignerCertificate.Subject); thumbprint: $($s.SignerCertificate.Thumbprint)"
  $sigOk = if ($expectedSigner) { $s.Status -eq 'Valid' -and $s.SignerCertificate.Subject -ceq $expectedSigner } else { $s.Status -eq 'NotSigned' -and $null -eq $s.SignerCertificate }
  if (-not $sigOk) { Stop-Check 'SIGNATURE CHECK FAILED.' }
  if (-not $expectedSigner) { 'NOT SIGNED YET: Windows reports the MSI as not signed, as expected while HarfStudio has no signed Windows release.' }
  $p = Get-MsiProperty $msi @('ProductVersion', 'UpgradeCode')
  "msi: ProductVersion $($p.ProductVersion); UpgradeCode $($p.UpgradeCode)"
  if ($p.ProductVersion -ne $V -or $p.UpgradeCode -ne $expectedUpgradeCode) { Stop-Check 'NOT THIS RELEASE OF HARFSTUDIO: the MSI''s version or UpgradeCode is wrong.' }
  "ALL CHECKS PASSED: $msi"
}
```

**2. Install, after the user's yes.** Use the file and the SHA-256 that step 1 printed (its
`ALL CHECKS PASSED` and `SHA-256 OK` lines). Before you ask for the yes, tell the user:
- while the installer is not signed yet (step 1 printed `NOT SIGNED YET`): that HarfStudio's Windows
  installer is not signed yet; that its SHA-256 matched the release's `SHA256SUMS`; and that
  Windows' permission prompt will show the publisher as "Unknown", not Brilliant Zone SPC;
- once it is signed: that Windows will ask for permission, and that they should check that the
  publisher is **Brilliant Zone SPC**.

The user answers the permission prompt (Rule 4). A newer HarfStudio replaces an older one by itself.
Windows Installer refuses to replace a newer version with an older one. The block checks the SHA-256
and the signature again (the same `$expectedSigner` rule as step 1), runs Windows Installer with its
normal window, and after a successful install removes step 1's file and folder.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $msi = '<the file from step 1>'
  $sha256 = '<the SHA-256 from step 1>'
  # The signing certificate's Subject, exactly as Get-AuthenticodeSignature shows it.
  # Empty while there is no signed Windows release: the MSI must then be NotSigned, with no signer.
  $expectedSigner = ''
  $dir = Split-Path -Parent $msi
  if ((Split-Path -Leaf $dir) -notmatch '^harfstudio-[0-9a-f]{8}(-[0-9a-f]{4}){3}-[0-9a-f]{12}$') { throw "$msi is not the file step 1 checked." }
  $got = (Get-FileHash -Algorithm SHA256 -LiteralPath $msi).Hash.ToLower()
  if ($got -ne $sha256.Trim().ToLower()) { throw "SHA-256 MISMATCH: expected '$sha256', got '$got'." }
  $s = Get-AuthenticodeSignature -FilePath $msi
  $sigOk = if ($expectedSigner) { $s.Status -eq 'Valid' -and $s.SignerCertificate.Subject -ceq $expectedSigner } else { $s.Status -eq 'NotSigned' -and $null -eq $s.SignerCertificate }
  if (-not $sigOk) { throw 'SIGNATURE CHECK FAILED.' }
  $msiArgs = @('/i', "`"$msi`"")
  $p = Start-Process -FilePath (Join-Path $env:SystemRoot 'System32\msiexec.exe') -ArgumentList $msiArgs -Wait -PassThru
  "msiexec exit code: $($p.ExitCode)"
  if ($p.ExitCode -eq 0 -or $p.ExitCode -eq 3010) {
    Remove-Item -LiteralPath $msi, (Join-Path $dir 'SHA256SUMS'), (Join-Path $dir 'install.log') -Force -ErrorAction SilentlyContinue
    [IO.Directory]::Delete($dir)
    "removed $dir"
  }
}
```

- To install somewhere else, add `'INSTALLFOLDER="D:\Apps\HarfStudio"'` to `$msiArgs` (a full
  path). The default is `C:\Program Files\HarfStudio`.
- Do not add `/qn` (no window): Windows then cannot ask for permission, and the install fails unless
  the shell is already elevated.

| Exit code | Meaning |
|---|---|
| 0 | installed |
| 3010 | installed; restart Windows to finish |
| 1602 | the user cancelled |
| 1603 | failed, for example because a newer HarfStudio is installed: run it again with a log (below) and read the log |
| 1925 | the account may not install programs for all users |

To write a log beside the file, change the `$msiArgs` line to:

```powershell
$msiArgs = @('/i', "`"$msi`"", '/l*v', "`"$(Join-Path $dir 'install.log')`"")
```

After the install, open HarfStudio from the Start menu, or with
`Start-Process "$env:ProgramFiles\HarfStudio\hs-app.exe"`.

## Check what is installed

- **Mac:** `/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' /Applications/HarfStudio.app/Contents/Info.plist`
  (or `~/Applications/...`).
- **Windows:**

  ```powershell
  Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' |
    Where-Object DisplayName -eq 'HarfStudio' | Select-Object DisplayVersion, PSChildName
  ```

  `PSChildName` is the product code that uninstalling needs.

## Uninstall (after the user's yes)

- **Route A:** `harfstudio uninstall`.
- **Mac:** quit HarfStudio, then move the app to the Trash:

  ```sh
  APP=/Applications/HarfStudio.app; [ -e "$APP" ] || APP="$HOME/Applications/HarfStudio.app"
  mv "$APP" "$HOME/.Trash/HarfStudio-removed-$(date +%Y%m%d%H%M%S).app"
  ```

- **Windows:** Settings → Apps → Installed apps → HarfStudio → Uninstall, or
  `Start-Process msiexec.exe -ArgumentList '/x', '<product code>' -Wait`.

The user's settings and models stay (Rule 6). Delete them only if the user asks.

## Report to the user

When you are done, tell the user:
- the HarfStudio version you installed, and where;
- the checks that passed: the SHA-256, and the signature (Mac: HarfStudio's team `CB37DVZ572`,
  notarized by Apple; Windows: the signer, or, while the installer is not signed yet, that Windows
  reported it as not signed; then the version and the UpgradeCode);
- that HarfStudio asks before it downloads its text-recognition models, the first time it needs
  them. When an update brings a new text-recognition model, HarfStudio downloads it once in the
  background (up to about 4 GB) and removes the old one when the new one is ready. On Windows PCs with an NVIDIA graphics card, it can also download NVIDIA's CUDA runtime from
  NVIDIA's own server, after the user accepts NVIDIA's licence.
- that HarfStudio is free for personal, non-commercial use (a business or an organisation writes
  to support@harf.one first), and that help is in the chat at `https://harf.one/en/help`;
- that once a day HarfStudio asks `api.harf.one` whether a newer version exists. It sends no ID
  and nothing about the user's documents, and the user can turn it off in HarfStudio's settings.

If you stopped, say at which step, what the check printed, and that nothing was installed.

## Facts

| What | Value |
|---|---|
| Releases | `https://github.com/dbugom/harfstudio/releases`, tags `v<version>` |
| File address | `https://github.com/dbugom/harfstudio/releases/download/v<version>/<file>` |
| File names | every file in a release carries the release's version |
| Checksums | `SHA256SUMS` in each release: lines of `<sha256>  <file>` |
| Mac bundle identifier | `com.dbugom.harfstudio` |
| Mac team (Apple Developer ID) | `CB37DVZ572` |
| Mac app | `/Applications/HarfStudio.app`, or `~/Applications/HarfStudio.app` |
| Windows signer | none yet: the Windows installer is not signed (Windows reports `NotSigned`; the permission prompt shows the publisher "Unknown"). The first signed Windows release puts the certificate's Subject (publisher Brilliant Zone SPC) in both `$expectedSigner` lines |
| Windows UpgradeCode | `{CADAF83B-0C5F-436C-B994-FC20CFF840FD}` |
| Windows app | `C:\Program Files\HarfStudio\hs-app.exe`, Start menu entry "HarfStudio" |
| User data, Mac | `~/Library/Application Support/HarfStudio`, `~/Library/Caches/HarfStudio`, `~/Library/Logs/HarfStudio` |
| User data, Windows | `%LOCALAPPDATA%\HarfStudio` |
| Installer crate | `https://crates.io/crates/harfstudio` |
