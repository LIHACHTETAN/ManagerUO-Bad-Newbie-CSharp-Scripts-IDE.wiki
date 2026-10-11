[Українська](API-UO-CheckLag) · [Русский](RU-API-UO-CheckLag) · [English](EN-API-UO-CheckLag) · [Deutsch](DE-API-UO-CheckLag) · [Français](FR-API-UO-CheckLag) · [Italiano](IT-API-UO-CheckLag) · [Español](ES-API-UO-CheckLag) · [繁體中文](ZH-TW-API-UO-CheckLag) · [日本語](JA-API-UO-CheckLag) · [한국어](KO-API-UO-CheckLag)

# UO.CheckLag

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? arg0);
int UO.CheckLag(object? arg0, object? arg1);
```

Überprüft, ob innerhalb der vorgegebenen Zeit eine neue Antwort vom Spieleserver empfangen wurde. Praktisch, bevor das Skript nach einer Netzwerkverzögerung fortgesetzt wird.

## Parameter

- `timeout` – Timeout / timeoutMS – Wartezeit für einen Versuch in Millisekunden, konvertiert in int. Ein negativer Wert ist auf Null begrenzt. Mit 0 kann die Anfrage gesendet werden, es wird jedoch keine Antwort erwartet; Es ist keine unendliche Auszeit.
- `timeoutMS` – Timeout / timeoutMS – Wartezeit für einen Versuch in Millisekunden, konvertiert in int. Ein negativer Wert ist auf Null begrenzt. Mit 0 kann die Anfrage gesendet werden, es wird jedoch keine Antwort erwartet; Es ist keine unendliche Auszeit.
- `retries` – Wiederholungen – Gesamtzahl der Versuche, nicht die Zahl der zusätzlichen Wiederholungen. Konvertiert in int und ist von unten auf eins begrenzt. Zum Beispiel (250, 3) – bis zu drei Versuche bei 250 ms; eine erfolgreiche Antwort schließt die Prüfung vorzeitig ab.

## Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – neue Antwort empfangen; 0 (Bedingung nicht erfüllt) – die Anfrage ist nicht möglich oder die Frist ist abgelaufen. Einzelparameterregistrierung object? gibt tatsächlich dieses int zurück. Dabei handelt es sich nicht um den Ping-Wert oder die Anzahl der Versuche.

## Verhalten

- CheckLag() unternimmt einen Versuch und wartet bis zu 10000 ms. CheckLag(timeoutMS) – ein Versuch mit der angegebenen Erwartung. CheckLag(Timeout, Wiederholungen) wiederholt die Prüfung, bis sie erfolgreich ist oder die Gesamtzahl der Versuche erschöpft ist.
- Durch Warten wird das aufrufende Skript verzögert, anstatt die Spielaktion zu bestätigen. Der Befehl stellt keine erneute Verbindung her und ändert die Netzwerkeinstellungen nicht. Der Server antwortet möglicherweise nicht auf Echo: Ein Fehler allein beweist nicht, dass die Verbindung unterbrochen wurde. Der Zeitpunkt hängt auch von der Ablaufplanung ab; Rufen Sie nicht für jeden Frame eine aktive Prüfung auf. Das Anhalten des Skripts unterbricht die Wartezeit.
- [UO.GetPing](DE-API-UO-GetPing) · [UO.CheckLag](DE-API-UO-CheckLag) · [UO.IsOnline](DE-API-UO-IsOnline)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. CheckLag – 1 – direktes Skript

**Parameter und Ablauf:**

- Ein Formular ohne Parameter kann bis zu 10 Sekunden warten. true bedeutet eine neue Echoantwort. Das Verstecken wird durch einen separaten Befehl aufgerufen und kann durch die Spielmechanik außer Kraft gesetzt werden.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. CheckLag — 2 — Skriptfunktion

**Parameter und Ablauf:**

- 250 – Warten auf einen Versuch, 3 – Gesamtzahl der Versuche. Bei Erfolg werden keine weiteren Versuche unternommen; mit 0 wird das Skript nicht fortgesetzt. Dies ist keine 250 ms-Ping-Messung oder drei zusätzliche Wiederholungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. CheckLag – 3 – Szenarioklasse

**Parameter und Ablauf:**

- CanContinue(timeoutMs, Versuche) prüft zuerst UO.IsOnline, dann die neueste Antwort. false und 0 sind für dieses Prädikat äquivalent. 500 ms und 2 Versuche werden separat angegeben; Die Funktion löst keine automatische Wiederverbindung aus.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
