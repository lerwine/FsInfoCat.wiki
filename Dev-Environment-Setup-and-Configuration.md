> [Home](Home) &rArr; [Setup and Configuration](Setup-and-Configuration) | [Development Operations](Dev-Ops)

------------------------------------------------------------------------------------------------------------

## Development Setup

### 1. Install Application Dependencies

- [Microsoft .NET SDK 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- [PowerShell Core](https://github.com/powershell/powershell)
- [SQLite](https://www.sqlite.org/download.html)
- [Microsoft Visual Studio Code](https://code.visualstudio.com)

#### Optional Applications

The following are applications that are not required, but can be helpful for development and troubleshooting:

- [DB Browser for SQLite](https://sqlitebrowser.org/dl)
- [GitHub Desktop](https://github.com/apps/desktop)
- [CodeQL CLI](https://docs.github.com/en/code-security/codeql-cli)

### 2. Global Tools setup

From Visual Studio Code, open a terminal (Ctrl+\`) and run the following commands:

```powershell
dotnet tool install --global dotnet-ef
dotnet tool install --global dotnet-aspnet-codegenerator
dotnet tool install --global dotnet-outdated-tool
```

### 3. Install / Upgrade Pester

> The instructions in this section are adapted from the [Install Instructions on Pester's website](https://pester.dev/docs/introduction/installation).

Before upgrading Pester, check to see if you are already running version 5 (or later). Open Terminal in VS Code (Ctrl+\`) and run the following command:

```powershell
(Get-Module -ListAvailable -Name 'Pester') | Select-Object -ExpandProperty 'Version'
```

#### Upgrading from version 3

Open PowerShell as administrator and run the following commands:

```powershell
$module = "$($env:ProgramFiles)\WindowsPowerShell\Modules\Pester";
takeown /F $module /A /R
icacls $module /reset
icacls $module /grant "*S-1-5-32-544:F" /inheritance:d /T
Remove-Item -Path $module -Recurse -Force -Confirm:$false
Install-Module -Name Pester -Force -SkipPublisherCheck
```

#### Upgrading from version 4

Open PowerShell as administrator and run the following commands:

```powershell
Uninstall-Module -Name Pester -Force -ErrorAction Stop
Install-Module -Name Pester -Force -SkipPublisherCheck
```

### 4. Initialize local repository

1. Create local repository of [FsInfoCat](https://github.com/lerwine/FsInfoCat) solution.
2. In Visual Studio Code, open the FsInfoCat solution, click on Extensions Listing button ![Extensions Button](./img/ExtensionsButton.png), install recommended extensions.
   - [CodeQL for VS Code](https://docs.github.com/en/code-security/codeql-for-vs-code) is optional if you haven't installed CodeQL CLI.

------------------------------------------------------------------------------------------------------------

> [Home](Home) &rArr; [Setup and Configuration](Setup-and-Configuration) | [Development Operations](Dev-Ops)
