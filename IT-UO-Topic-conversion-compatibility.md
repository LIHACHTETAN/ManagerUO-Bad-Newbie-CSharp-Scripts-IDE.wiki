[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Conversione e compatibilità

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Converte numeri, serial e formati di script legacy. Un nome compatibile può avere restrizioni o un'operazione esplicitamente vietata: questo è indicato sulla carta.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Hex / int | [UO.Hex2Int](IT-API-UO-Hex2Int) · [UO.Int2Hex](IT-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](IT-API-UO-EUO2ID) · [UO.EUO2Type](IT-API-UO-EUO2Type) · [UO.EUO2Inj](IT-API-UO-EUO2Inj) · [UO.Inj2EUO](IT-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](IT-API-UO-GetEasyUO) · [UO.SetEasyUO](IT-API-UO-SetEasyUO) |
| Conversione di tipo | [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) · [C# e libreria standard](IT-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Conversione

[UO.Hex2Int](IT-API-UO-Hex2Int) · [UO.Int2Hex](IT-API-UO-Int2Hex) · [UO.ScanInt](IT-API-UO-ScanInt) · [UO.EUO2ID](IT-API-UO-EUO2ID) · [UO.EUO2Inj](IT-API-UO-EUO2Inj) · [UO.EUO2Type](IT-API-UO-EUO2Type) · [UO.Inj2EUO](IT-API-UO-Inj2EUO)

### Limiti di compatibilità

[UO.BoxHack](IT-API-UO-BoxHack) · [UO.ShutdownWindows](IT-API-UO-ShutdownWindows)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Int2Hex

[Parametri, risultato e tutti gli scenari](IT-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Parametri, risultato e tutti gli scenari](IT-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
