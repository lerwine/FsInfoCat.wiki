- [Search/replace patterns](#searchreplace-patterns)
  - [Add Working category](#add-working-category)
  - [Remove Working category](#remove-working-category)
  - [Add Ignore](#add-ignore)
  - [Remove Ignore](#remove-ignore)
  - [Obsolete references](#obsolete-references)
  - [Not Implemented](#not-implemented)
  - [Matching parantheses](#matching-parantheses)
  - [Matching braces](#matching-braces)
  - [Remove converter from binding](#remove-converter-from-binding)
  - [Remove bound attribute](#remove-bound-attribute)
  - [Add command to markup](#add-command-to-markup)
  - [Add Attribute to markup](#add-attribute-to-markup)
  - [Replace attribute](#replace-attribute)
  - [Textbox To Label](#textbox-to-label)
  - [Dependency Property Refactor #1](#dependency-property-refactor-1)
  - [Dependency Property Refactor #1b](#dependency-property-refactor-1b)
  - [Dependency Property Refactor #2](#dependency-property-refactor-2)
  - [Dependency Property Refactor #2b](#dependency-property-refactor-2b)
  - [Dependency Property Refactor #3](#dependency-property-refactor-3)
  - [Dependency Property Refactor #3b](#dependency-property-refactor-3b)
  - [Dependency Property Refactor #4](#dependency-property-refactor-4)
  - [Dependency Property Refactor #4b](#dependency-property-refactor-4b)
- [Build Tasks](#build-tasks)
- [Git Commands](#git-commands)
  - [Update forked repository from upstream](#update-forked-repository-from-upstream)
- [MVC Web App CRUD scaffolding](#mvc-web-app-crud-scaffolding)
- [WPF Desktop App Window MVVM scaffolding](#wpf-desktop-app-window-mvvm-scaffolding)
- [Creating Dependency Properties for WPF View Models (Desktop App)](#creating-dependency-properties-for-wpf-view-models-desktop-app)
- [Generating and testing password hashes](#generating-and-testing-password-hashes)

> [Home](Home) | [Setup and Configuration](Setup%20and%20Configuration)

-------------------------------------------------------

## Search/replace patterns

### Add Working category

```re
\[Test,\s+Property\("Priority",\s+(\d+)\)(,\s+Ignore(\(("[^"]*")?\))?,)?\]
[Test, Property("Priority", $1)$2, NUnit.Framework.Category("Working")]
```

### Remove Working category

```re
\[Test, Property\("Priority",\s+(\d+)\)(,\s+Ignore(\(("[^"]*")?\))?,)?\s+NUnit.Framework.Category\("Working"\)\]
[Test, Property("Priority", $1)$2]
```

### Add Ignore

```re
\[Test,\s+Property\("Priority",\s+(\d+)\)(,\s+NUnit.Framework.Category\("Working"\))?\]
[Test, Property("Priority", $1), Ignore$2]
```

### Remove Ignore

```re
\[Test, Property\("Priority",\s+(\d+)\),\s+Ignore(,\s+NUnit.Framework.Category\("Working"\))?\]
[Test, Property("Priority", $1)$2]
```

### Obsolete references

```re
\[(System\.)?Obsolete(\(("[^"]*")?\))?\]
```

### Not Implemented

```re
throw new (System\.)?NotImplementedException\(
```

### Matching parantheses

```re
^[^()]*(?>(?>(?'open'\()[^()]*)+(?>(?'-open'\))[^()]*)+)+(?(open)(?!))$
```

### Matching braces

```re
[^{}]*(?>(?>(?'open'\{)[^{}]*)+(?>(?'-open'\})[^{}]*)+)*(?(open)(?!))
```

### Remove converter from binding

```re
(\s*,\s*)?Converter=[^",{}]*(?>(?>(?'open'\{)[^",{}]*)+(?>(?'-open'\})[^",{}]*)+)*(?(open)(?!))\s*
```

### Remove bound attribute

```re
[\s\r\n]+(?!Text|Content|Checked|Margin|Padding)\w+="\{Binding (?!(ElementName|RelativeSource)=)[^"{}]+(?>(?>(?'open'\{)[^{}]*)+(?>(?'-open'\})[^{}]*)+)*(?(open)(?!))\}"
```

### Add command to markup

```re
<Button(?=\s)(((?!\s+(Style|Command)=)\s+[^\s/="]+="[^"]+")*\s+Style="\{DynamicResource SyncDisabledButton\}"((?!\s+Command=)\s+[^\s/="]+="[^"]+")*)\s*/>
```

```text
<Button$1 Command="{Binding SynchronizeNowCommand}"/>
```

### Add Attribute to markup

```re
<Button(?=(?:(?!\s+Style=)\s+[^\s/="]+="[^"]+")*\s+Style="\{DynamicResource SyncDisabledButton\}")((?:(?!\s+ToolTip=)\s+[^\s/="]+="[^"]+")+)\s*/>
```

```text
<Button$1 ToolTip="Synchronization disabled - no remote connection configured."/>
```

### Replace attribute

```re
<Button(?=(?:(?!\s+Style=)\s+[^\s/="]+="[^"]+")*\s+Style="\{DynamicResource SyncDisabledButton\}")((?:(?!\s+ToolTip=)\s+[^\s/="]+="[^"]+")*\s+)ToolTip="(?!Synchronization disabled - no remote connection configured\x")[^"]*"((?:\s+[^\s/="]+="[^"]+")*\s*/>)
```

```text
<Button$1ToolTip="Synchronization disabled - no remote connection configured."$2
```

```re
(<Page(?:Function)?(?:(?![\s\r\n]+Title=)[\s\r\n]+[^\s/="]+="[^"]+")*[\s\r\n]+)Title="([^"]+)"
```

```text
$1WindowTitle="$2"
```

```re
((?:\r\n?|\n)[^\S\r\n]+)internal\s+static\s+void\s+OnBuildEntity\(EntityTypeBuilder<(\w+)>\s+builder\)\s+=>\s+builder\.ToView\(VIEW_NAME\);(?![\s\r\n]+_)
```

```text
$1internal static void OnBuildEntity(EntityTypeBuilder<$2> builder)$1{$1    _ = builder.ToView(VIEW_NAME).HasKey(nameof(Id));$1    _ = builder.Property($3$1}
```

```re
=>\s+builder\.ToView\(VIEW_NAME\);(?![\s\r\n]+_)
```

```text
=> builder.ToView(VIEW_NAME).HasKey(nameof(Id));
```

### Textbox To Label

```re
([\s\r\n]+)<TextBox Style="[^"]+" ToolTip="" Text="\{Binding (\w+)\}"/>
```

```text
$1<Label Padding="{DynamicResource DefaultSpacingTopLeft}" Content="$2"/>$1<TextBox Margin="{DynamicResource DefaultSpacingLeft}" Style="{DynamicResource MultiLineReadOnlyValueTextBox}" Text="{Binding $2}"/>
```

### Dependency Property Refactor #1

With generic entity type, string type, and no change call-back

```re
DependencyProperty\.Register\(nameof\((\w+)\),[\s\r\n]*typeof\(string\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(("[^"]*"|null|\w+\.\w+)\)\);[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Owner Class Name
$3:
    Entity Type Name (generic)
$4:
    Default Value
$5:
    New Line
$6
    Indent

```text
ColumnPropertyBuilder<string, $2<$3>>$5$6    .Register(nameof(IVolumeListItemWithFileSystem.$1))$5$6    .DefaultValue($4)$5$6    .AsReadWrite();$5$5$6
```

### Dependency Property Refactor #1b

With generic entity type, string type, and no change call-back

```re
DependencyProperty\.RegisterReadOnly\(nameof\((\w+)\),[\s\r\n]*typeof\(string\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(("[^"]*"|null|\w+\.\w+)\)\);[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Owner Class Name
$3:
    Entity Type Name (generic)
$4:
    Default Value
$5:
    New Line
$6
    Indent

```text
ColumnPropertyBuilder<string, $2<$3>>$5$6    .Register(nameof(IVolumeListItemWithFileSystem.$1))$5$6    .DefaultValue($4)$5$6    .AsReadOnly();$5$5$6
```

### Dependency Property Refactor #2

With generic entity type and no change call-back (not intended for strings)

```re
DependencyProperty\.Register\(nameof\((\w+)\),[\s\r\n]*typeof\((\w+\??)\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(((?:\w+\.)?\w+|default\(\w+\))\)\);[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Property Type
$3:
    Owner Class Name
$4:
    Entity Type Name (generic)
$5:
    Default Value
$6:
    New Line
$7
    Indent

```text
ColumnPropertyBuilder<$2, $3<$4>>$6$7    .Register(nameof(IVolumeListItemWithFileSystem.$1))$6$7    .DefaultValue($5)$6$7    .AsReadWrite();$6$6$7
```

### Dependency Property Refactor #2b

With generic entity type and no change call-back (not intended for strings)

```re
DependencyProperty\.RegisterReadOnly\(nameof\((\w+)\),[\s\r\n]*typeof\((\w+\??)\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(((?:\w+\.)?\w+|default\(\w+\))\)\);[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Property Type
$3:
    Owner Class Name
$4:
    Entity Type Name (generic)
$5:
    Default Value
$6:
    New Line
$7
    Indent

```text
ColumnPropertyBuilder<$2, $3<$4>>$6$7    .Register(nameof(IVolumeListItemWithFileSystem.$1))$6$7    .DefaultValue($5)$6$7    .AsReadOnly();$6$6$7
```

### Dependency Property Refactor #3

With generic entity type and string value type

```re
DependencyProperty\.Register\(nameof\((\w+)\),[\s\r\n]*typeof\(string\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(("[^"]*"|null|\w+\.\w+),[\s\r\n]*[^=]+=>[\s\r\n]*\([^)]+\)\??\.On\w+\((?:\S+\s+as\s+string,[\s\r\n]*\S+\s+as\s+string|\([^)]+\)[^()]+\([^)]+\)[^)]+)\){3};[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Owner Class Name
$3:
    Entity Type Name (generic)
$4:
    Default Value
$5:
    NewLine
$6:
    Indent

```text
ColumnPropertyBuilder<string, $2<$3>>$5$6    .RegisterEntityMapped<$3>(nameof(IVolumeListItemWithFileSystem.$1))$5$6    .DefaultValue($4)$5$6    .OnChanged((d, oldValue, newValue) => (d as $2<$3>)?.On$1PropertyChanged(oldValue, newValue))$5$6    .CoerseWith(NonWhiteSpaceOrEmptyStringCoersion.Default).AsReadWrite();$5$5$6
```

### Dependency Property Refactor #3b

With generic entity type and string value type

```re
DependencyProperty\.RegisterReadOnly\(nameof\((\w+)\),[\s\r\n]*typeof\(string\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(("[^"]*"|null|\w+\.\w+),[\s\r\n]*[^=]+=>[\s\r\n]*\([^)]+\)\??\.On\w+\((?:\S+\s+as\s+string,[\s\r\n]*\S+\s+as\s+string|\([^)]+\)[^()]+\([^)]+\)[^)]+)\){3};[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Owner Class Name
$3:
    Entity Type Name (generic)
$4:
    Default Value
$5:
    NewLine
$6:
    Indent

```text
ColumnPropertyBuilder<string, $2<$3>>$5$6    .RegisterEntityMapped<$3>(nameof(IVolumeListItemWithFileSystem.$1))$5$6    .DefaultValue($4)$5$6    .OnChanged((d, oldValue, newValue) => (d as $2<$3>)?.On$1PropertyChanged(oldValue, newValue))$5$6    .CoerseWith(NonWhiteSpaceOrEmptyStringCoersion.Default).AsReadOnly();$5$5$6
```

### Dependency Property Refactor #4

With generic entity type, not intended for strings

```re
DependencyProperty\.Register\(nameof\((\w+)\),[\s\r\n]*typeof\((\w+\??)\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(((?:\w+\.)?\w+|default\(\w+\)),[\s\r\n]*\([^),]+,[^),]+\)[\s\r\n]*=>[\s\r\n]*\([^)]+\)\??\.On\w+\(\([^)]+\)[^()]+\([^)]+\)[^)]+\){3};[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Property Type
$3:
    Owner Class Name
$4:
    Entity Type Name (generic)
$5:
    Default Value
$6:
    New Line
$7:
    Indent

```text
ColumnPropertyBuilder<$2, $3<$4>>$6$7    .RegisterEntityMapped<$4>(nameof(IVolumeListItemWithFileSystem.$1))$6$7    .DefaultValue($5)$6$7    .OnChanged((d, oldValue, newValue) => (d as $3<$4>)?.On$1PropertyChanged(oldValue, newValue))$6$7    .AsReadWrite();$6$6$7
```

### Dependency Property Refactor #4b

With generic entity type, not intended for strings

```re
DependencyProperty\.RegisterReadOnly\(nameof\((\w+)\),[\s\r\n]*typeof\((\w+\??)\),[\s\r\n]*typeof\(([^)<]+)<(\w+)>\),[\s\r\n]*new[\s\r\n]PropertyMetadata\(((?:\w+\.)?\w+|default\(\w+\)),[\s\r\n]*\([^),]+,[^),]+\)[\s\r\n]*=>[\s\r\n]*\([^)]+\)\??\.On\w+\(\([^)]+\)[^()]+\([^)]+\)[^)]+\){3};[ \t]*(\r?\n)[\r\n]*([ \t]+)
```

$1:
    Property Name
$2:
    Property Type
$3:
    Owner Class Name
$4:
    Entity Type Name (generic)
$5:
    Default Value
$6:
    New Line
$7:
    Indent

```text
ColumnPropertyBuilder<$2, $3<$4>>$6$7    .RegisterEntityMapped<$4>(nameof(IVolumeListItemWithFileSystem.$1))$6$7    .DefaultValue($5)$6$7    .OnChanged((d, oldValue, newValue) => (d as $3<$4>)?.On$1PropertyChanged(oldValue, newValue))$6$7    .AsReadOnly();$6$6$7
```

## Build Tasks

| Name                                  | Project / Solution      | Config  | RID       | TargetFramework | Publish / Deploy Dir                        | Log File                           |
| ------------------------------------- | ----------------------- | ------- | --------- | --------------- | ------------------------------------------- | ---------------------------------- |
| Publish All              | FsInfoCat.sln           | Release | win10-x64 | netcoreapp3.1   | ?                                           | Publish.Sln.Release.log            |
| Publish PS Module (Desktop)           | FsInfoCat.PS.csproj     | Release | win10-x64 | net461          | Setup\Distro\PS\FsInfoCat-Win64-Desktop.zip | FsInfoCat.PS.Desktop.Release.log   |
| Publish PS Module (Linux)             | FsInfoCat.PS.csproj     | Release | linux-x64 | netcoreapp3.1   | Setup\Distro\PS\FsInfoCat-Linux-NETCore.zip | FsInfoCat.PS.Linux.Release.log     |
| Publish PS Module (OSX)               | FsInfoCat.PS.csproj     | Release | osx-x64   | netcoreapp3.1   | Setup\Distro\PS\FsInfoCat-OSX-NETCore.zip   | FsInfoCat.PS.OSX.Release.log       |
| Run Unit Tests                        | FsInfoCat.Test.csproj   | Debug   | (current) | netcoreapp3.1   | n/a                                         | n/a                                |
| Build All                | FsInfoCat.sln           | Debug   | win10-x64 | netcoreapp3.1   | n/a                                         | All.Debug.log                      |
| Build PS Module (Desktop)             | FsInfoCat.PS.csproj     | Debug   | win10-x64 | net461          | Setup\bin\FsInfoCat                         | FsInfoCat.PS.Desktop.Debug.log     |
| Build PS Module (Linux)               | FsInfoCat.PS.csproj     | Debug   | linux-x64 | netcoreapp3.1   | Setup\bin\FsInfoCat                         | FsInfoCat.PS.Linux.Debug.log       |
| Build PS Module (OSX)                 | FsInfoCat.PS.csproj     | Debug   | osx-x64   | netcoreapp3.1   | Setup\bin\FsInfoCat                         | FsInfoCat.PS.OSX.Debug.log         |
| Build Web App                         | FsInfoCat.Web.csproj    | Debug   | win10-x64 | netcoreapp3.1   | n/a                                         | FsInfoCat.Web.Debug.log            |
| Build PS Module          | FsInfoCat.PS.csproj     | Debug   | win10-x64 | netcoreapp3.1   | Setup\bin\FsInfoCat                         | FsInfoCat.PS.Win64Core.Debug.log   |
| Build Test Project                    | FsInfoCat.Test.csproj   | Debug   | (current) | netcoreapp3.1   | n/a                                         | FsInfoCat.Test.log                 |
| Build Common Library (.NET Framework) | FsInfoCat.csproj        | Debug   | (current) | net461          | n/a                                         | FsInfoCat.Desktop.Debug.log        |
| Build Common Library     | FsInfoCat.csproj        | Debug   | (current) | netcoreapp3.1   | n/a                                         | FsInfoCat.Win64Core.Debug.log      |
| Build Common Library (Linux)          | FsInfoCat.csproj        | Debug   | (current) | netcoreapp3.1   | n/a                                         | FsInfoCat.Linux.Debug.log          |
| Build Common Library (OSX)            | FsInfoCat.csproj        | Debug   | (current) | netcoreapp3.1   | n/a                                         | FsInfoCat.OSX.Debug.log            |
| Build TestHelper Module               | TestHelper.csproj       | Debug   | (current) | netstandard2.0  | dev\bin\TestHelper                          | TestHelper.log                     |
| Build DevHelper Module                | DevHelper.csproj        | Debug   | (current) | netstandard2.0  | dev\bin\DevHelper                           | DevHelper.log                      |
| Build Text Template Host              | StandaloneT4Host.csproj | Debug   | (current) | net472          | Setup\Distro\Util\T4.zip                    | StandaloneT4Host.log               |
| Publish Web App                       | FsInfoCat.Web.csproj    | Release | (current) | netcoreapp3.1   | ?                                           | FsInfoCat.Web.Release.log          |
| Publish PS Module        | FsInfoCat.PS.csproj     | Release | win10-x64 | netcoreapp3.1   | Setup\Distro\PS\FsInfoCat-Win64-NETCore.zip | FsInfoCat.PS.Win64Core.Release.log |

## Git Commands

### Update forked repository from upstream

```powershell
git pull --tags origin main
git fetch upstream
git merge upstream/main
git push origin main:main
cd wiki
git pull origin master
git fetch
```

## MVC Web App CRUD scaffolding

1. Create a new model class in the `src\FsInfoCat.Web\Controllers` folder.
   - You can run the `Add-MvcScaffold.ps1` script to create the class. It will then ask if you want to
   proceed to create the controller and views. You can answer 'no' if you want to modify the model before
   creating the controller and views.
2. Creat the controller and views.
   1. Run the `Add-MvcScaffold.ps1` script. When it prompts you for the name, give the name of the model
   object (without the extension).

## WPF Desktop App Window MVVM scaffolding

Run the `Add-WpfScaffold.ps1` script. When it prompts you for a name, give a camel-cased name,
which starts with a capital letter and containing only numbers and letters.
This should not end in `Window` or `ViewModel`, since the files created will have that appended to the name you give.

## Creating Dependency Properties for WPF View Models (Desktop App)

Run the `New-DependencyProperty.ps1` script. After answering a series of prompts,
the c# code for the new dependency property will be copied to the windows clipboard.

## Generating and testing password hashes

Run the `PasswordHelper.ps1` script to create and testing password hash strings that are compatible with those stored in the database.

-------------------------------------------------------

> [Home](Home) | [Setup and Configuration](Setup%20and%20Configuration)
