[Українська](API-UO-GetAutoSellDelay) · [Русский](RU-API-UO-GetAutoSellDelay) · [English](EN-API-UO-GetAutoSellDelay) · [Deutsch](DE-API-UO-GetAutoSellDelay) · [Français](FR-API-UO-GetAutoSellDelay) · [Italiano](IT-API-UO-GetAutoSellDelay) · [Español](ES-API-UO-GetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-GetAutoSellDelay) · [日本語](JA-API-UO-GetAutoSellDelay) · [한국어](KO-API-UO-GetAutoSellDelay)

# UO.GetAutoSellDelay

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetAutoSellDelay();
```

Liest die aktuelle automatische Verkaufsverzögerung aus dem Kundenprofil.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int – aktuelle Verzögerung in Millisekunden. Die vom Setter geschriebenen Werte sind auf 0…65535 begrenzt. 0 bedeutet keine zusätzliche Verzögerung; Das ist kein Fehler. Wenn kein geladenes Profil vorhanden ist, wird 3 zurückgegeben. Beim Lesen wird weder die Artikelmenge zurückgegeben noch die Transaktion bestätigt.

## Verhalten

- Die Einstellung gilt allgemein für das aktuelle Profil: Änderungen in einem anderen Skript oder UI sind beim nächsten Lesen sichtbar. Null ist eine gültige Einstellung, kein Zeichen fehlender Daten und kein Grund, den alten Skript-Cache zurückzugeben.
- Der Standardwert ist 3 ms. Nach dem Senden einer automatischen Operation legt der Manager die Zeit für die nächste erlaubte Operation fest. Früher eingetroffene Lieferantenlisten werden von diesem Durchlauf nicht verarbeitet; Der Getter löst keine Wartezeit aus und sendet selbst keinen Kauf/Verkauf.
- Hierbei handelt es sich nicht um Verzögerungs-MassMove, Drag/Drop oder manuellen Handel. Der neue Wert wird bei der Planung der nächsten Verzögerung angewendet; das bereits zugeordnete Moment wird nicht neu berechnet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zeigt die aktuelle Verzögerung an – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Verzögerung – Zeit in Millisekunden.
- Der Wert spiegelt das Profil zum Zeitpunkt des Anrufs wider. Der gespeicherte var wird später nicht aktualisiert.

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. Einstellung ändern und begrenzten Wert lesen – Skriptfunktion

**Parameter und Ablauf:**

- Setter erhält 70000 ms; das zulässige Maximum beträgt 65535. Das Beispiel ändert die Profileinstellung.
- „actual“ muss 65535 enthalten, wenn das Profil geladen wird. Getter gibt den tatsächlichen eingeschränkten Wert zurück und nicht das ursprüngliche Argument 70000.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. Unterscheiden Sie zwischen Null- und Nicht-Null-Verzögerung – Szenarioklasse

**Parameter und Ablauf:**

- Null wird explizit geprüft. Dieses Beispiel ändert das Profil nicht.
- Null Latenz bedeutet nicht, dass der Vorgang abgeschlossen wurde. Überprüfen Sie die Spielobjekte, um das Ergebnis der Transaktion zu ermitteln.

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
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
