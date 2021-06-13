> [Home](Home) | [Setup and Configuration](Setup%20and%20Configuration) | [Development Operations](Dev-Ops)

---------------------------------------------------------------------------------------------

## Initial Configuration

Follow the instructions in the [Test Environment Setup Page](Test%20Environment%20Setup) to initialize the database.

## Development Setup

These steps are required for active development and are not required for the testing environent.

### Visual Studio Code Setup

1. Install Visual Studio
    - This was developed using [Microsoft Visual Studio Enterprise 2019](https://visualstudio.microsoft.com/vs/).
    Compatibility with future versions may very.
2. Install the [Extension Manager](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.ExtensionManager2019) extension.
3. Using the Extension Manager, import the file [Resources/Config/extensions.vsext](../../Resources/Config/extensions.vsext),
    which installs the following extensions:
    - Azure Data Lake and Stream Analytics Tools
    - GhostDoc Community
    - GitHub Extension for Visual Studio
    - Microsoft Visual Studio Installer Projects
    - SQLite and SQL Server Compact Toolbox

### SQLite Development Support

1. Install [DB Browser for SQLite](https://sqlitebrowser.org/blog/version-3-12-2-released/).

1. Open Visual Studio Code and click on Extensions Listing button ![Extensions Button](./img/ExtensionsButton.png) and install recommended extensions.
2. Install NPM support for VS Code:
    - From Extensions Listing, Look for the npm extesion and click 'Install' button if it is shown
    ![alt](./img/NpmExtension.png).
    - [Reference Page](https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script)
3. Install TypeScript Compiler
   1. Open Terminal (Ctrl+\`)
   2. Run command `npm install -g typescript`
4. Restart Visual Studio Code.

### Global Tools setup

Open Terminal (Ctrl+\`) and run the following commands:

```powershell
dotnet tool install --global dotnet-ef
dotnet tool install --global dotnet-aspnet-codegenerator --version 3.1.4
dotnet tool install --global Microsoft.Web.LibraryManager.Cli
```

---------------------------------------------------------------------------------------------

> [Home](Home) | [Setup and Configuration](Setup%20and%20Configuration) | [Development Operations](Dev-Ops)
