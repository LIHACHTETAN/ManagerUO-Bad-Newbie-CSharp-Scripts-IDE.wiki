[Українська](API-UO-BookGetPageText) · [Русский](RU-API-UO-BookGetPageText) · [English](EN-API-UO-BookGetPageText) · [Deutsch](DE-API-UO-BookGetPageText) · [Français](FR-API-UO-BookGetPageText) · [Italiano](IT-API-UO-BookGetPageText) · [Español](ES-API-UO-BookGetPageText) · [繁體中文](ZH-TW-API-UO-BookGetPageText) · [日本語](JA-API-UO-BookGetPageText) · [한국어](KO-API-UO-BookGetPageText)

# UO.BookGetPageText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.BookGetPageText(object? arg0);
```

Liest den Text einer Seite des zuletzt geöffneten Buches.

## Parameter

- `Page` – Seitenzahl von 1, nicht serial Buch. Die Obergrenze ist die Anzahl der vom Server gemeldeten Seiten.

## Rückgabewert

string – Seitenzeilen, getrennt durch ein Zeilenumbruchzeichen, ohne Leerzeilen am Ende. Eine leere Zeichenfolge wird auch zurückgegeben, wenn die Arbeitsmappe nicht geöffnet ist, die Seite noch nicht empfangen wurde oder die Nummer falsch ist. Dies ist kein Hinweis darauf, dass die Seite existiert oder beschreibbar ist.

## Verhalten

- Öffnen Sie zunächst das gewünschte Buch mit einer Spielaktion. Die Befehle verwenden das zuletzt geöffnete Buch: ID Buch wird nicht akzeptiert. Wenn Sie mehrere Bücher haben, stellen Sie sicher, dass Sie das richtige auswählen. Get liest bereits geladene Seiten und fordert nicht selbst die fehlende Seite an.
- Im Manager werden die Inhalte des Buches in der Sitzung gespeichert und stehen ohne Grafiken zur Verfügung. Durch das Schließen des Spielfensters werden das Buch und den Entwurf gespeichert, beim erneuten Öffnen werden sie wiederhergestellt. Durch das Schließen einer Arbeitsmappe wird diese aus den geöffneten Arbeitsmappen entfernt. Durch das Unterbrechen der Verbindung werden die Serverbücher zurückgesetzt.
- Änderungen sind nur für das Buch verfügbar, das Sie bearbeiten. Ungültige Seiten oder zu lange Texte werden abgelehnt. BookSetText prüft alle Seiten vor der ersten Übermittlung: Eine fehlerhafte verspätete Seite führt nicht zu einem teilweisen Schreiben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Übungsszenario – Szenariofunktion

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
