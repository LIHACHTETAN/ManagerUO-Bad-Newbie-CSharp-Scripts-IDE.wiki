[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Conversion & Compatibility

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Converts numbers, serial and old script formats. A compatible name may have restrictions or an explicitly prohibited operation - this is indicated on the card.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Hex / int | [UO.Hex2Int](EN-API-UO-Hex2Int) · [UO.Int2Hex](EN-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](EN-API-UO-EUO2ID) · [UO.EUO2Type](EN-API-UO-EUO2Type) · [UO.EUO2Inj](EN-API-UO-EUO2Inj) · [UO.Inj2EUO](EN-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](EN-API-UO-GetEasyUO) · [UO.SetEasyUO](EN-API-UO-SetEasyUO) |
| Type Conversion | [C# and standard library](EN-CSharp-Language-Manual) [C# and standard library](EN-CSharp-Language-Manual) [C# and standard library](EN-CSharp-Language-Manual) [C# and standard library](EN-CSharp-Language-Manual) [C# and standard library](EN-CSharp-Language-Manual) · [C# and standard library](EN-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## All theme commands

### Conversion

[UO.Hex2Int](EN-API-UO-Hex2Int) · [UO.Int2Hex](EN-API-UO-Int2Hex) · [UO.ScanInt](EN-API-UO-ScanInt) · [UO.EUO2ID](EN-API-UO-EUO2ID) · [UO.EUO2Inj](EN-API-UO-EUO2Inj) · [UO.EUO2Type](EN-API-UO-EUO2Type) · [UO.Inj2EUO](EN-API-UO-Inj2EUO)

### Compatibility Limits

[UO.BoxHack](EN-API-UO-BoxHack) · [UO.ShutdownWindows](EN-API-UO-ShutdownWindows)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Int2Hex

[Parameters, result and all scenarios](EN-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Parameters, result and all scenarios](EN-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
