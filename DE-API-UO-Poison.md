[Українська](API-UO-Poison) · [Русский](RU-API-UO-Poison) · [English](EN-API-UO-Poison) · [Deutsch](DE-API-UO-Poison) · [Français](FR-API-UO-Poison) · [Italiano](IT-API-UO-Poison) · [Español](ES-API-UO-Poison) · [繁體中文](ZH-TW-API-UO-Poison) · [日本語](JA-API-UO-Poison) · [한국어](KO-API-UO-Poison)

# UO.Poison

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

Verwendet bei Bedarf die Fertigkeit „Vergiftung“ auf ein bestimmtes Ziel.

## Parameter

- `target` – Optionaler serial/Ziel-Alias. Keine Argumente – nur UseSkill("Poisoning"). Mit Argument - UseSkillAtTarget("Vergiftung", Ziel).

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Der registrierte Legacy-Befehl ist kein Getter für Giftresistenz oder Giftstatus. Der Zweig beschwört die Fertigkeit und wirft sie ab 1/0.
- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn die Fertigkeit nicht akzeptiert wird, wird das Ziel abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet bei Bedarf die Fertigkeit „Vergiftung“ auf ein bestimmtes Ziel.

```csharp
UO.Poison();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Der registrierte Legacy-Befehl ist kein Getter für Giftresistenz oder Giftstatus. Der Zweig beschwört die Fertigkeit und wirft sie ab 1/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn die Fertigkeit nicht akzeptiert wird, wird das Ziel abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
