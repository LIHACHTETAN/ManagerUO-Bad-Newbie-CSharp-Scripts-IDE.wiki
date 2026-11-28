[Українська](API-UO-CancelMenu) · [Русский](RU-API-UO-CancelMenu) · [English](EN-API-UO-CancelMenu) · [Deutsch](DE-API-UO-CancelMenu) · [Français](FR-API-UO-CancelMenu) · [Italiano](IT-API-UO-CancelMenu) · [Español](ES-API-UO-CancelMenu) · [繁體中文](ZH-TW-API-UO-CancelMenu) · [日本語](JA-API-UO-CancelMenu) · [한국어](KO-API-UO-CancelMenu)

# UO.CancelMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.CancelMenu();
```

Entfernt alle registrierten automatischen Hooks aus alten Client-Server-Menüs.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Ruft den ClearMenuHooks-Manager an. Einzelne und dauerhafte Auswahlregeln werden entfernt, einschließlich AutoMenu und WaitMenu. Dieser Befehl schließt bereits geöffnete Menüs nicht; Hierfür wird CloseMenu verwendet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

### 1. Alle Hooks entfernen – direktes Skript

**Parameter und Ablauf:**

- Die Entfernung gilt für den gesamten Satz von Client-Menü-Hooks.

```csharp
UO.CancelMenu();
```

### 2. Aktion einschränken AutoMenu - Skriptfunktion

**Parameter und Ablauf:**

- Der Haken wird sofort entfernt; Zukünftig passende Menüs werden nicht mehr automatisch ausgewählt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

### 3. Stoppen Sie die automatische Auswahl und schließen Sie das Menü – Skriptklasse

**Parameter und Ablauf:**

- Der erste Befehl entfernt Hooks; Der zweite bricht separat geöffnete alte Menüs ab.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.CancelMenu()` — `UO.CancelMenu()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-6b8a413e6e01e9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](DE-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
