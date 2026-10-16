[Українська](API-UO-InfoGump) · [Русский](RU-API-UO-InfoGump) · [English](EN-API-UO-InfoGump) · [Deutsch](DE-API-UO-InfoGump) · [Français](FR-API-UO-InfoGump) · [Italiano](IT-API-UO-InfoGump) · [Español](ES-API-UO-InfoGump) · [繁體中文](ZH-TW-API-UO-InfoGump) · [日本語](JA-API-UO-InfoGump) · [한국어](KO-API-UO-InfoGump)

# UO.InfoGump

## C# signatures

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

## Behavior and result

Info queries return their data to the script. With an attached game window they additionally open a table with field names, separate values, dividers, selection, Ctrl+C and scrolling. No graphical controls are created without a renderer. Reports cover data available to the client; private server state is unavailable.

InfoGump() and chat InfoGump last / Info Gump Last Gump read the latest active server window. An explicit ID selects a particular window. Inspector windows do not replace the latest server gump. InfoGumps returns the list and displays it when a renderer is attached.

## Parameters

- `gump` — Server gump ID or index; -1 selects the last active one.

Configure the prefix in C# Scripts IDE; # below is an example. Separate parameters with spaces; quotes keep text in one argument. id means serial and type means graphic. xy x y [z] selects the first loaded object at the point; type alone resolves the first matching loaded object. The third argument of InfoTile(x,y,map) is a map number, not Z.

## Chat commands

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

## Complete C# examples

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

## Internal calls

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
