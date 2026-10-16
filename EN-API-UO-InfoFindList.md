[Українська](API-UO-InfoFindList) · [Русский](RU-API-UO-InfoFindList) · [English](EN-API-UO-InfoFindList) · [Deutsch](DE-API-UO-InfoFindList) · [Français](FR-API-UO-InfoFindList) · [Italiano](IT-API-UO-InfoFindList) · [Español](ES-API-UO-InfoFindList) · [繁體中文](ZH-TW-API-UO-InfoFindList) · [日本語](JA-API-UO-InfoFindList) · [한국어](KO-API-UO-InfoFindList)

# UO.InfoFindList

## C# signatures

```csharp
string UO.InfoFindList();
```

## Behavior and result

Info queries return their data to the script. With an attached game window they additionally open a table with field names, separate values, dividers, selection, Ctrl+C and scrolling. No graphical controls are created without a renderer. Reports cover data available to the client; private server state is unavailable.

Info inspects an item or mobile; InfoTile inspects land/statics; InfoGump inspects a selected server window; InfoGumps lists active server windows. Without arguments Info and InfoTile request a graphical target. Headless scripts must supply an explicit serial or coordinates; the parameterless return string is a target prompt, not the later selected report.

## Parameters

No parameters.

Configure the prefix in C# Scripts IDE; # below is an example. Separate parameters with spaces; quotes keep text in one argument. id means serial and type means graphic. xy x y [z] selects the first loaded object at the point; type alone resolves the first matching loaded object. The third argument of InfoTile(x,y,map) is a map number, not Z.

## Chat commands

```text
#infofindlist
```

## Complete C# examples

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### 1

```csharp
UO.Print(UO.InfoFindList());
```

### 2

```csharp
string ReadDefinitions() => UO.InfoFindList();
UO.Print(ReadDefinitions());
```

### 3

```csharp
string report = UO.InfoFindList();
foreach (string line in report.Split('\n'))
    UO.Print(line);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoFindList());
    }
}
```

## Internal calls

```text
CSharpGameApi.InfoFindList
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoFindList
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
