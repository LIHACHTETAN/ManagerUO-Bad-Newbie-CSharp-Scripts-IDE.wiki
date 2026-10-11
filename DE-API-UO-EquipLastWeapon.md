[Українська](API-UO-EquipLastWeapon) · [Русский](RU-API-UO-EquipLastWeapon) · [English](EN-API-UO-EquipLastWeapon) · [Deutsch](DE-API-UO-EquipLastWeapon) · [Français](FR-API-UO-EquipLastWeapon) · [Italiano](IT-API-UO-EquipLastWeapon) · [Español](ES-API-UO-EquipLastWeapon) · [繁體中文](ZH-TW-API-UO-EquipLastWeapon) · [日本語](JA-API-UO-EquipLastWeapon) · [한국어](KO-API-UO-EquipLastWeapon)

# UO.EquipLastWeapon

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.EquipLastWeapon();
```

Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand an.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Bridge speichert _lastRightHand und _lastLeftHand. Ein rechts ungleich Null serial wird Equip(OneHanded) übertragen, ein ungleich Null links - Equip(TwoHanded). Leere Einträge werden übersprungen. Dabei handelt es sich um zwei mögliche Anfragen, nicht um eine atomar bestätigte Wiederherstellung durch den Server.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Waffe wiederherstellen – direktes Skript

**Parameter und Ablauf:**

- Es werden nur gespeicherte Bridge-serial-Zeiger verwendet.

```csharp
UO.EquipLastWeapon();
```

### 2. Wenn eine Verbindung besteht - Skriptfunktion

**Parameter und Ablauf:**

- Verbindungstests werden durchgeführt, bevor Anfragen gesendet werden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Wiederherstellungsverfahren – Skriptklasse

**Parameter und Ablauf:**

- Ein vollständig deklarierter Helfer führt dazu, dass ein Satz Hände wiederhergestellt wird.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```
