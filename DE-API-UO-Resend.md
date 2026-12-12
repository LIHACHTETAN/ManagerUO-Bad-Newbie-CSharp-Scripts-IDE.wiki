[Українська](API-UO-Resend) · [Русский](RU-API-UO-Resend) · [English](EN-API-UO-Resend) · [Deutsch](DE-API-UO-Resend) · [Français](FR-API-UO-Resend) · [Italiano](IT-API-UO-Resend) · [Español](ES-API-UO-Resend) · [繁體中文](ZH-TW-API-UO-Resend) · [日本語](JA-API-UO-Resend) · [한국어](KO-API-UO-Resend)

# UO.Resend

Hide blendet geladene Objekte lokal aus, ohne Hiding zu verwenden. Resend/Resync hebt dieses Ausblenden auf und stellt den vorherigen Zeichenstatus wieder her, auch nach mehrfachem Hide. Objektdaten und das serverseitige Hidden bleiben unverändert.


[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Resend();
```

Sendet eine Anfrage zur Neusynchronisierung der Welt.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Resync sendet NetClient.Socket.Send_Resync im Spielthread. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<!-- CLIENT-SERVER-RESEND -->
## Serverbefehl im Chat

Geben Sie im normalen Spielchat `resend` mit dem Befehlspräfix Ihres Servers ein. Verwendet Ihr Server einen Apostroph, geben Sie beispielsweise `'resend` ein. Der Client erkennt ein oder mehrere Satz- oder Sonderzeichen direkt vor `resend` und ignoriert die Groß- und Kleinschreibung. Sobald die Nachricht erfolgreich gesendet wurde, stellt der Einzelclient oder SessionHost die Anzeige geladener Objekte wieder her, die mit `Hide` lokal ausgeblendet wurden. Das geschieht sofort, ohne auf eine Bestätigung des Servers zu warten. Der Server bestimmt weiterhin die Sichtbarkeit der Objekte, die er selbst verborgen hat.

Informationen zum lokalen Ausblenden finden Sie unter [UO.Hide](DE-API-UO-Hide).

**Implementierung** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:369` · `Project_Full/src/ClassicUO.Client/Game/Sessions/DetachedSessionGameView.cs:755` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:41` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:80`

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sendet eine Anfrage zur Neusynchronisierung der Welt.

```csharp
UO.Resend();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Resync sendet NetClient.Socket.Send_Resync im Spielthread. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.Resend()` — `UO.Resend()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](DE-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
