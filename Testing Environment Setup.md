## Software Components

Download and install the following software (compatible future versions may work as well):
1. [Microsoft .NET 5.0 SDK](https://dotnet.microsoft.com/download)
2. [PowerShell 7](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell)
3. [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/vs/)
    a. Install [Extension Manager](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.ExtensionManager2019) extension.
    b. Using the Extension Manager, import the file [Resources/Config/extensions.vsext](../../Resources/Config/extensions.vsext),
        which installs the following extensions:
        - Azure Data Lake and Stream Analytics Tools
        - GhostDoc Community
        - GitHub Extension for Visual Studio
        - Microsoft Visual Studio Installer Projects
        - SQLite and SQL Server Compact Toolbox

## Warning - Incomplete

The remainder of this document needs to be updated...

## Database Setup

1. Follow the instructions in the [Database Setup Instructions Page](Database%20Setup%20Instructions) to initialize the database.

### Configure Authentication

Open Terminal (Ctrl+\`) and run the following commands:

```powershell
dotnet tool install --global dotnet-user-secrets
```

After the database has been created, you will need to create the password hash for administrative login:

1. Run the `PasswordHelper.ps1` script to generate a password hash.
2. Open `CreateDb.sql` and find the command that starts with `INSERT INTO dbo.Account`.
3. In the `Values` clause, locate the value following immediately following `'admin'`. This is the password hash for the
administrative account. Replace the existing password hash with the one that was generated in step 1.
4. Open a connection to the database and execute the script to create the tables. Any existing tables will be deleted and re-created.

### Configure Database Connection

1. Open the `src\FsInfoCat.Web\FsInfoCat.Web.csproj` file. If the `UserSecretsId` element existings within `Project/PropertyGroup`, remove it.
2. Open the `src\FsInfoCat.Web\appsettings.json` file and modify the `ConnectionStrings/FsInfoCat` property. This contains a sequence of *key*__=__*value* pairs that are separated by semicolons.
3. Enable secret storage and store database password:
    Open Terminal (Ctrl+\`) and run the following commands:
    *(Replace `password in quotes` with the actual database password)*

    ```powershell
    cd src/FsInfoCat.WebApp
    dotnet user-secrets init
    dotnet user-secrets set "DBPassword" "password in quotes"`
    ```

## Testing Setup

These steps are required in order to run the unit tests.

### Upgrade Pester

> The instructions in this section are adapted from the [Install Instructions on Pester's website](https://pester.dev/docs/introduction/installation).

Before upgrading Pester, check to see if you are already running version 5 (or later). Open Terminal (Ctrl+\`) and run the following command:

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

-------------------------------------------------------------------

> [Home](../../README) | [Setup and Configuration](../README)
