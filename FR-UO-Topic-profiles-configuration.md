[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Profils et configuration

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Profils, paramètres d'enregistrement, valeurs globales et raccourcis clavier. La valeur d'exécution globale et la variable de procédure locale ont des durées de vie différentes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| GetProfile | [UO.GetProfile](FR-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](FR-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](FR-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](FR-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](FR-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](FR-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](FR-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](FR-API-UO-GetGlobal) · [UO.SetGlobal](FR-API-UO-SetGlobal) · [UO.GListGet](FR-API-UO-GListGet) · [UO.GListSet](FR-API-UO-GListSet) · [UO.GListSize](FR-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](FR-API-UO-GetEasyUO) · [UO.SetEasyUO](FR-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](FR-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Profils

[UO.GetProfile](FR-API-UO-GetProfile) · [UO.ProfileName](FR-API-UO-ProfileName) · [UO.ProfileShardName](FR-API-UO-ProfileShardName) · [UO.ChangeProfile](FR-API-UO-ChangeProfile) · [UO.ExtChangeProfile](FR-API-UO-ExtChangeProfile) · [UO.ResetProfile](FR-API-UO-ResetProfile) · [UO.SaveConfig](FR-API-UO-SaveConfig) · [UO.ReqProfile](FR-API-UO-ReqProfile) · [UO.ClientProfilePath](FR-API-UO-ClientProfilePath) · [UO.ClientPath](FR-API-UO-ClientPath) · [UO.SetMulPath](FR-API-UO-SetMulPath)

### Variables globales

[UO.GetGlobal](FR-API-UO-GetGlobal) · [UO.SetGlobal](FR-API-UO-SetGlobal) · [UO.GetEasyUO](FR-API-UO-GetEasyUO) · [UO.SetEasyUO](FR-API-UO-SetEasyUO) · [UO.GListClear](FR-API-UO-GListClear) · [UO.GListGet](FR-API-UO-GListGet) · [UO.GListPosName](FR-API-UO-GListPosName) · [UO.GListPosValue](FR-API-UO-GListPosValue) · [UO.GListSet](FR-API-UO-GListSet) · [UO.GListSize](FR-API-UO-GListSize)

### Raccourcis clavier / Paramètres

[UO.LoadHotkeys](FR-API-UO-LoadHotkeys) · [UO.SaveHotkeys](FR-API-UO-SaveHotkeys) · [UO.Set](FR-API-UO-Set) · [UO.SetDefault](FR-API-UO-SetDefault)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetGlobal

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetGlobal)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[Paramètres, résultat et tous les scénarios](FR-API-UO-SetGlobal)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```
