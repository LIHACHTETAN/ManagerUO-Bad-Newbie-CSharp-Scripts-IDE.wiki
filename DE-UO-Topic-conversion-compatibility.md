[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Konvertierung und Kompatibilität

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Konvertiert Zahlen, serial und ältere Skriptformate. Ein kompatibler Name kann Einschränkungen oder einen ausdrücklich verbotenen Vorgang aufweisen – dies ist auf der Karte angegeben.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Hex / int | [UO.Hex2Int](DE-API-UO-Hex2Int) · [UO.Int2Hex](DE-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](DE-API-UO-EUO2ID) · [UO.EUO2Type](DE-API-UO-EUO2Type) · [UO.EUO2Inj](DE-API-UO-EUO2Inj) · [UO.Inj2EUO](DE-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](DE-API-UO-GetEasyUO) · [UO.SetEasyUO](DE-API-UO-SetEasyUO) |
| Typkonvertierung | [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) [C# und Standardbibliothek](DE-CSharp-Language-Manual) · [C# und Standardbibliothek](DE-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Konvertierung

[UO.Hex2Int](DE-API-UO-Hex2Int) · [UO.Int2Hex](DE-API-UO-Int2Hex) · [UO.ScanInt](DE-API-UO-ScanInt) · [UO.EUO2ID](DE-API-UO-EUO2ID) · [UO.EUO2Inj](DE-API-UO-EUO2Inj) · [UO.EUO2Type](DE-API-UO-EUO2Type) · [UO.Inj2EUO](DE-API-UO-Inj2EUO)

### Kompatibilitätsgrenzen

[UO.BoxHack](DE-API-UO-BoxHack) · [UO.ShutdownWindows](DE-API-UO-ShutdownWindows)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Int2Hex

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
