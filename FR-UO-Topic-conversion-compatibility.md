[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Conversion et compatibilité

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Convertit les nombres, serial et les formats de script hérités. Un nom compatible peut avoir des restrictions ou une opération explicitement interdite - ceci est indiqué sur la carte.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Hex / int | [UO.Hex2Int](FR-API-UO-Hex2Int) · [UO.Int2Hex](FR-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](FR-API-UO-EUO2ID) · [UO.EUO2Type](FR-API-UO-EUO2Type) · [UO.EUO2Inj](FR-API-UO-EUO2Inj) · [UO.Inj2EUO](FR-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](FR-API-UO-GetEasyUO) · [UO.SetEasyUO](FR-API-UO-SetEasyUO) |
| Conversion de types | [C# et bibliothèque standard](FR-CSharp-Language-Manual) [C# et bibliothèque standard](FR-CSharp-Language-Manual) [C# et bibliothèque standard](FR-CSharp-Language-Manual) [C# et bibliothèque standard](FR-CSharp-Language-Manual) [C# et bibliothèque standard](FR-CSharp-Language-Manual) · [C# et bibliothèque standard](FR-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Conversion

[UO.Hex2Int](FR-API-UO-Hex2Int) · [UO.Int2Hex](FR-API-UO-Int2Hex) · [UO.ScanInt](FR-API-UO-ScanInt) · [UO.EUO2ID](FR-API-UO-EUO2ID) · [UO.EUO2Inj](FR-API-UO-EUO2Inj) · [UO.EUO2Type](FR-API-UO-EUO2Type) · [UO.Inj2EUO](FR-API-UO-Inj2EUO)

### Limites de compatibilité

[UO.BoxHack](FR-API-UO-BoxHack) · [UO.ShutdownWindows](FR-API-UO-ShutdownWindows)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Int2Hex

[Paramètres, résultat et tous les scénarios](FR-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Paramètres, résultat et tous les scénarios](FR-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
