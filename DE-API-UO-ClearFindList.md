[Українська](API-UO-ClearFindList) · [Русский](RU-API-UO-ClearFindList) · [English](EN-API-UO-ClearFindList) · [Deutsch](DE-API-UO-ClearFindList) · [Français](FR-API-UO-ClearFindList) · [Italiano](IT-API-UO-ClearFindList) · [Español](ES-API-UO-ClearFindList) · [繁體中文](ZH-TW-API-UO-ClearFindList) · [日本語](JA-API-UO-ClearFindList) · [한국어](KO-API-UO-ClearFindList)

# UO.ClearFindList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

Entfernt die Definitionen eines benannten Suchsatzes oder aller Sätze AddFindList der aktuellen Laufzeit. Wird vor der Neukonfiguration von Filtern verwendet, um eine Anhäufung von Regeln zu verhindern.

## Parameter

- `list` – Der Name des Regelsatzes, zum Beispiel „loot“. Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente. Fehlt das Argument, werden ALLE Definitionen von AddFindList in dieser Laufzeit entfernt.

## Rückgabewert

void: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht auf true/1. Der Status der Definitionen kann abgeleitet werden UO.InfoFindList(); die Suche selbst wird separat über UO.FindList() gestartet.

## Verhalten

- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- Ein nicht vorhandener Name ist sicher: Es wird nichts gelöscht. Der Befehl entfernt keine Spielgegenstände, löscht Ignore nicht und bricht die Bewegung nicht ab.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Einen Satz neu konfigurieren – direktes Skript

**Parameter und Ablauf:**

- Innerhalb von BuildLoot wird nur Beute gelöscht. Andere benannte Sätze dieses Skripts bleiben erhalten.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

### 2. Saisonales Set ersetzen, Ersatz behalten – Skriptfunktion

**Parameter und Ablauf:**

- Das SEASON-Register ist nicht wichtig. Reserve bleibt; In der Saison gibt es jetzt nur noch das neue type/hue. Nach der Bereinigung wird zunächst der Datensatz hinzugefügt, anschließend ist die Suche nach Namen möglich.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3. Vollständiger Reset vor neuem Skriptmodus – Skriptklasse

**Parameter und Ablauf:**

- ClearFindList() wirkt sich auf alle Definitionen der aktuellen Laufzeit aus, daher ist eine selbstbenennende Form normalerweise besser für eine Bibliotheksprozedur.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
