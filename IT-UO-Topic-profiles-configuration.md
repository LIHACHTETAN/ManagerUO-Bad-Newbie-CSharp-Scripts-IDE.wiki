[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Profili e configurazione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Profili, salvataggio delle impostazioni, valori globali e tasti di scelta rapida. Il valore di runtime globale e la variabile di procedura locale hanno durate diverse.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| GetProfile | [UO.GetProfile](IT-API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](IT-API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](IT-API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](IT-API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](IT-API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](IT-API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](IT-API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](IT-API-UO-GetGlobal) · [UO.SetGlobal](IT-API-UO-SetGlobal) · [UO.GListGet](IT-API-UO-GListGet) · [UO.GListSet](IT-API-UO-GListSet) · [UO.GListSize](IT-API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](IT-API-UO-GetEasyUO) · [UO.SetEasyUO](IT-API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](IT-API-UO-SetMulPath) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Profili

[UO.GetProfile](IT-API-UO-GetProfile) · [UO.ProfileName](IT-API-UO-ProfileName) · [UO.ProfileShardName](IT-API-UO-ProfileShardName) · [UO.ChangeProfile](IT-API-UO-ChangeProfile) · [UO.ExtChangeProfile](IT-API-UO-ExtChangeProfile) · [UO.ResetProfile](IT-API-UO-ResetProfile) · [UO.SaveConfig](IT-API-UO-SaveConfig) · [UO.ReqProfile](IT-API-UO-ReqProfile) · [UO.ClientProfilePath](IT-API-UO-ClientProfilePath) · [UO.ClientPath](IT-API-UO-ClientPath) · [UO.SetMulPath](IT-API-UO-SetMulPath)

### Variabili globali

[UO.GetGlobal](IT-API-UO-GetGlobal) · [UO.SetGlobal](IT-API-UO-SetGlobal) · [UO.GetEasyUO](IT-API-UO-GetEasyUO) · [UO.SetEasyUO](IT-API-UO-SetEasyUO) · [UO.GListClear](IT-API-UO-GListClear) · [UO.GListGet](IT-API-UO-GListGet) · [UO.GListPosName](IT-API-UO-GListPosName) · [UO.GListPosValue](IT-API-UO-GListPosValue) · [UO.GListSet](IT-API-UO-GListSet) · [UO.GListSize](IT-API-UO-GListSize)

### Tasti di scelta rapida/Impostazioni

[UO.LoadHotkeys](IT-API-UO-LoadHotkeys) · [UO.SaveHotkeys](IT-API-UO-SaveHotkeys) · [UO.Set](IT-API-UO-Set) · [UO.SetDefault](IT-API-UO-SetDefault)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetGlobal

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetGlobal)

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

[Parametri, risultato e tutti gli scenari](IT-API-UO-SetGlobal)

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
