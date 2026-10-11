[Українська](API-UO-GumpAutoTextEntry) · [Русский](RU-API-UO-GumpAutoTextEntry) · [English](EN-API-UO-GumpAutoTextEntry) · [Deutsch](DE-API-UO-GumpAutoTextEntry) · [Français](FR-API-UO-GumpAutoTextEntry) · [Italiano](IT-API-UO-GumpAutoTextEntry) · [Español](ES-API-UO-GumpAutoTextEntry) · [繁體中文](ZH-TW-API-UO-GumpAutoTextEntry) · [日本語](JA-API-UO-GumpAutoTextEntry) · [한국어](KO-API-UO-GumpAutoTextEntry)

# UO.GumpAutoTextEntry

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.

## Parameter

- `TextEntryID` - int - genaues ID des Elements des entsprechenden Typs. Dies ist kein Index, keine GumpID und kein serial-Fenster; 0 ist das übliche ID, ohne Ersetzung des ersten Elements.
- `Value` - string – Feldtext, einschließlich einer Leerzeile zum Löschen. Einschränkungen hinsichtlich der Länge und zulässigen Zeichen des Feldes selbst bleiben erhalten.

## Rückgabewert

void – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.

## Verhalten

- Überprüft zunächst vorhandene Fenster in der aktuellen Schnittstellenreihenfolge, dann neue oder aktualisierte Serverlayouts. Wird einmalig beim ersten Treffer des Typs und ID ausgelöst. Verwenden Sie für ein bestimmtes Fenster NumGump* mit einem Index.
- Alle ausstehenden Felder werden vor den automatischen Schaltflächenantworten angewendet. Wiederholung desselben Typs und ID in einem Skript ersetzt einen Wert, der noch nicht ausgeführt wurde. Limit – 1024 ausstehende Client-Felder; Eine Überschreitung führt zu einem Skriptfehler.
- Der normale Abschluss des Vorgangs erspart das Warten. Wenn Sie den Eigentümer oder Terminate mit seinem Namen stornieren, werden seine Wartezeiten entfernt; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.
- Durch ein Feld begrenzter Text kann gekürzt oder abgelehnt werden; Das gefundene Element verbraucht weiterhin eine einmalige Aktion. Der Befehl sendet keine Schaltflächenantwort und wartet nicht auf den Server. Verwenden Sie zur Überprüfung GetGumpInfo/NumGumpTextEntry.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Sofortige Befüllung – direktes Skript

**Parameter und Ablauf:**

- Der erste Parameter 33 ist ein Beispiel ID des gewünschten Elements; Ersetzen Sie es durch das echte ID von InfoGump. Der zweite ist der einzustellende Wert. Wenn kein Element vorhanden ist, bleibt die Aktion ausstehend.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

### 2. Vor dem Öffnen ausfüllen – Skriptfunktion

**Parameter und Ablauf:**

- 33 ist ID des Elements, 100 ist ein Beispiel für eine Bestätigungs-ButtonID, 0x40001234 ist serial des Objekts, das das Formular öffnet. Ersetzen Sie alle drei Werte durch Ihre eigenen. Das Feld wird vor der Antwort ausgefüllt, auch wenn das Fenster später eintrifft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Ersetzen eines ausstehenden Werts – Skriptklasse

**Parameter und Ablauf:**

- Beide Anrufe verwenden ID 33. Ist das Element noch nicht erschienen, gilt der letzte Wert. Ist das Fenster bereits geöffnet, werden beide Änderungen sofort der Reihe nach durchgeführt.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```
