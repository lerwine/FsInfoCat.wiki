> [Home](Home) &rArr; [Setup and Configuration](Setup-and-Configuration) | [Development Environment Setup](Dev-Environment-Setup-and-Configuration)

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
- [Git Commands](#git-commands)
  - [Update forked repository from upstream](#update-forked-repository-from-upstream)
- [Generating and testing password hashes](#generating-and-testing-password-hashes)

---------------------------------------------------------------------------------------------------------------------------------------------------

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

## Generating and testing password hashes

Run the `PasswordHelper.ps1` script to create and testing password hash strings that are compatible with those stored in the database.

---------------------------------------------------------------------------------------------------------------------------------------------------

> [Home](Home) &rArr; [Setup and Configuration](Setup-and-Configuration) | [Development Environment Setup](Dev-Environment-Setup-and-Configuration)
