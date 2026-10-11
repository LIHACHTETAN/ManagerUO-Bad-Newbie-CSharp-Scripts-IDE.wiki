[Українська](API-UO-ClearShopList) · [Русский](RU-API-UO-ClearShopList) · [English](EN-API-UO-ClearShopList) · [Deutsch](DE-API-UO-ClearShopList) · [Français](FR-API-UO-ClearShopList) · [Italiano](IT-API-UO-ClearShopList) · [Español](ES-API-UO-ClearShopList) · [繁體中文](ZH-TW-API-UO-ClearShopList) · [日本語](JA-API-UO-ClearShopList) · [한국어](KO-API-UO-ClearShopList)

# UO.ClearShopList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearShopList();
```

Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Löscht BackNewbieAutoBuyRules und BackNewbieAutoSellRules, deaktiviert die gemeinsame Nutzung von AutoBuy/AutoSell, aktualisiert OptionsGump und speichert das Profil. Die Liste der Beute ändert sich nicht; Das Fehlen eines Profils führt zu einer leeren Aktion.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.

```csharp
UO.ClearShopList();
```

### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Entfernen Sie die Regel zum Kauf von Bandagen zusammen mit den übrigen Handelsregeln.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

## Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```
