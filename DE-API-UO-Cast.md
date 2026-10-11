[Українська](API-UO-Cast) · [Русский](RU-API-UO-Cast) · [English](EN-API-UO-Cast) · [Deutsch](DE-API-UO-Cast) · [Français](FR-API-UO-Cast) · [Italiano](IT-API-UO-Cast) · [Español](ES-API-UO-Cast) · [繁體中文](ZH-TW-API-UO-Cast) · [日本語](JA-API-UO-Cast) · [한국어](KO-API-UO-Cast)

# UO.Cast

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Cast(object? arg0);
```

Fordert die Verwendung eines Zauberspruchs mit Namen an. Genau ein Parameter: spellName, zum Beispiel UO.Cast("Heal"). Das Ziel wird separat ausgewählt: mit der Maus über das erscheinende Fadenkreuz oder über WaitTargetObject vor Cast. Das Akzeptieren einer Anfrage bestätigt keinen erfolgreichen Effekt.

## Parameter

- `spellName` – Erforderliche Zeile – der englische Name des Zaubers in Anführungszeichen: „Heal“, „Cure“, „Greater Heal“. Namen werden nicht zusammen mit der Schnittstelle übersetzt. Das Wörterbuch erkennt auch integrierte Aliase und Buchstabierwörter. Die numerischen Werte ID, einschließlich der Zeichenfolge „29“, Ziel, Entfernung, Bekanntheit, maxZ und Warten sind keine Cast-Parameter. [Alle Namen und Schulen](DE-Spell-Catalog).

## Rückgabewert

int: 1/true – der Client hat die Anfrage angenommen; 0/false – der Name wird nicht erkannt oder die Anfrage wird lokal abgelehnt. Sie können if UO.Cast("Heal") { ... } schreiben oder mit 1/true vergleichen. Dabei handelt es sich nicht um ID-Zauber oder Heilungs-/Schadensnachweise. Ein fehlendes oder zusätzliches Argument verursacht einen Fehler. Der Befehl erwartet nicht das Zielen und die Vollendung des Zaubers.

## Verhalten

- Einzelform: UO.Cast(spellName). Es gibt keine zweiten oder nachfolgenden Argumente. Die Suche nach einem Ziel, das Vorbereiten einer Antwort, das Warten und das Löschen werden durch separate Befehle ausgeführt.
- Um manuell auszuwählen, löschen Sie Ihre vorherige Warteschlange CancelWaitTarget, rufen Sie Cast auf und klicken Sie mit dem Fadenkreuz auf das gewünschte Objekt. Cast selbst löscht die Warteschlange nicht: Das Skript hätte es im Voraus vorbereiten können.
- Rufen Sie für ein automatisches Ziel zuerst WaitTargetObject(serial/alias) und dann Cast(name) auf. Mit diesem Befehl können Sie auf das schnelle Ziel des Servers reagieren. Bereiten Sie für Zauber ohne Wirkungsbereich keine Antwort vor.
- Der Server bestimmt die Verfügbarkeit, Ressourcen, gültiges Ziel, Reichweite und Wirkung des Zaubers. Ein positives Ergebnis bestätigt lediglich die lokale Annahme der Anfrage.
- Die vorbereitete Warteschlange bleibt möglicherweise unbeaufsichtigt, wenn der Server ausfällt. Entfernen Sie es CancelWaitTarget nach einer begrenzten Wartezeit oder einem lokalen Fehler. Führen Sie keine anderen Skripte parallel zum Ziel aus.
- Eine akzeptierte Anfrage aktualisiert TicksSpell. Cast wartet nicht auf Animation, Heilung oder Veränderung HP. Der Katalog ID erläutert das interne Protokoll, ersetzt jedoch nicht den Namen im Argument.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Abhilfe: Ziel mit der Maus auswählen – direktes Skript

**Parameter und Ablauf:**

- Heilung ist das einzige Argument für Cast. Wählen Sie nach dem Start den Charakter mit dem Spielvisier aus. Überprüfen Sie den Serverausfall und das Ergebnis im Spiel.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Heilen: Separates Ziel für sich selbst – Skriptfunktion

**Parameter und Ablauf:**

- self – Argument WaitTargetObject; Heilen ist das einzige Argument für Cast. 3000 – drei Sekunden zum Zielen in diesem Beispiel, keine Garantie für den Abschluss der Heilung. Löscht abschließend die verbleibende Antwort und bei einem Fehler.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Volle Funktion für ausgewählte Verbündete – Szenarioklasse

**Parameter und Ablauf:**

- spellName, Ziel, cleanupDelayMs – Parameter Ihrer Funktion CastAtObject, keine Überladung UO.Cast. Intern akzeptiert Cast nur spellName. ASC wandelt die Zeichenfolge ID in eine Zahl um; 4000 – Verzögerung beim Löschen der Warteschlange. true bedeutet die Annahme der Anfrage, nicht den Erfolg der Behandlung.

## Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
