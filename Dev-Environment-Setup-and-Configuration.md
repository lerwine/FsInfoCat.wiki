> [Home](Home) &rArr; [Setup and Configuration](Setup-and-Configuration) | [Development Operations](Dev-Ops)

------------------------------------------------------------------------------------------------------------

## Development Setup

### 1. Install Application Dependencies

- [Microsoft .NET SDK 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- [PowerShell Core](https://github.com/powershell/powershell)
- [Pester](https://pester.dev)
- [SQLite](https://www.sqlite.org/download.html)
- [Microsoft Visual Studio Code](https://code.visualstudio.com)

### 2. Global Tools setup

From Visual Studio Code, open a terminal (Ctrl+\`) and run the following commands:

```powershell
dotnet tool install --global dotnet-ef
dotnet tool install --global dotnet-aspnet-codegenerator --version 3.1.4
dotnet tool install --global Microsoft.Web.LibraryManager.Cli
```

### 3. Initialize local repository

1. Create local repository of [FsInfoCat](https://github.com/lerwine/FsInfoCat) solution.
2. In Visual Studio Code, open the FsInfoCat solution, click on Extensions Listing button ![Extensions Button](./img/ExtensionsButton.png), install recommended extensions

### Optional Applications

The following are applications that are not required, but can be helpful for development and troubleshooting:

- [DB Browser for SQLite](https://sqlitebrowser.org/dl)
- [GitHub Desktop](https://github.com/apps/desktop)

------------------------------------------------------------------------------------------------------------

> [Home](Home) &rArr; [Setup and Configuration](Setup-and-Configuration) | [Development Operations](Dev-Ops)
