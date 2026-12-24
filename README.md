# OpenSSH for Windows

Latest builds of OpenSSH for Windows. 
Uses the source code maintained by Microsoft's AI vibecoders at https://github.com/PowerShell/openssh-portable

## Alternatives

The official Microsoft builds, available through Windows Update (optional features) or Chocolatey (under package `openssh`, and
previously under the package `win32-openssh`) are not updated, as they are still on OpenSSH 10.4 instead of OpenSSH 10.6.
They don't seem to care at all of that: https://github.com/PowerShell/openssh-portable/issues/900

[MLS-Software](https://www.mls-software.com/opensshd.html) also seems to be maintaining its own OpenSSH for Windows with major differences.
First, the project is a fork of an old unofficial Sourceforge project. Secondly, the build process seems opaque and he does not seem to
provide the source code or patches he uses in his builds.

The main advantages of this repo is to provide a way to install the latest development OpenSSH build released by Microsoft without bothering
to compile it yourself but still keeping everything around that build transparent, as it's just really one single GitHub Actions workflow.
It's very easy to install and keep updated as it should normally work for the three most used Windows package managers: Chocolatey, Scoop and WinGet.
I personally only use Chocolatey so the other ones are completely untested.
One other advantage of this repo is that it updates itself and does not require any human interaction, it rechecks for updates and optionally rebuilds
every two hours, and normally, unless the build process changes or patches stop working, it should not require me to change anything.
One last advantage is this repo allows for completely standalone OpenSSH builds: download a single ZIP, extract it, run OpenSSH from that directory.
You can keep the directory on the go on USB keys or whatever and use it probably anywhere, without needing administrator rights.

## Installation

First, make sure you've removed Microsoft's official SSH tools:

```powershell
# If you installed OpenSSH via Windows's optional features:
Remove-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
Remove-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
# then reboot

# If you installed OpenSSH via Chocolatey:
choco uninstall openssh
choco uninstall win32-openssh

# If you installed OpenSSH via WinGet:
winget uninstall --id Microsoft.OpenSSH.Preview

# If you installed OpenSSH via Scoop:
scoop uninstall openssh
```

### Scoop (easiest)

```powershell
scoop bucket add 0xeaf https://github.com/0xEAF/openssh-windows-builds
scoop install 0xeaf/openssh-0xeaf
```

### Chocolatey (recommended if you have it)

Only supported on Chocolatey 2.4.1 or newer.

```powershell
choco source add -n=0xeaf -s=https://0xeaf.github.io/openssh-windows-builds/choco/index.json
choco install openssh-0xeaf
```

### WinGet (not recommended)

This method is not recommended as it only installs it without update checking, as custom update repos do not exist in WinGet.

```bash
winget settings --enable LocalManifestFiles   # this command must be ran as admin
iwr https://0xeaf.github.io/openssh-windows-builds/winget/0xEAF.OpenSSH.yaml -OutFile openssh.yaml
winget install --manifest openssh.yaml
```

### Standalone

You can find standalone builds on the [Releases tab](https://github.com/0xEAF/openssh-windows-builds/releases/latest).
The ZIP can be downloaded, extracted and ran on any Windows machine. (probably)
