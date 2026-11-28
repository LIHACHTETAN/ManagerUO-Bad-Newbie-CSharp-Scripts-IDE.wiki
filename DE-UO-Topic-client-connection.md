[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Kunde & Verbindung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Verbindung, Welteintragsstatus, Latenz, Serveradresse und Charakterliste.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Connect | [UO.Connect](DE-UO-Topic-client-connection#uo-connect) |
| Disconnect | [UO.Disconnect](DE-UO-Topic-client-connection#uo-disconnect) |
| Connected | [UO.Connected](DE-UO-Topic-client-connection#uo-connected) |
| Online | [UO.Online](DE-UO-Topic-client-connection#uo-online) |
| Ping | [UO.GetPing](DE-UO-Topic-client-connection#uo-getping) |
| Server IP | [UO.GameServerIPString](DE-UO-Topic-client-connection#uo-gameserveripstring) |
| Shard Name | [UO.ShardName](DE-UO-Topic-client-connection#uo-shardname) |
| Shard Path | [UO.ShardPath](DE-UO-Topic-client-connection#uo-shardpath) |
| Zeichenliste | [UO.GetCharsListForShard](DE-UO-Topic-client-connection#uo-getcharslistforshard) |
| Resend | [UO.Resend](DE-UO-Topic-client-connection#uo-resend) |
| CheckLag | [UO.CheckLag](DE-UO-Topic-client-connection#uo-checklag) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Verbindung

[UO.Connect](DE-UO-Topic-client-connection#uo-connect) · [UO.Disconnect](DE-UO-Topic-client-connection#uo-disconnect) · [UO.Connected](DE-UO-Topic-client-connection#uo-connected) · [UO.Online](DE-UO-Topic-client-connection#uo-online) · [UO.IsOnline](DE-UO-Topic-client-connection#uo-isonline) · [UO.ConnectedTime](DE-UO-Topic-client-connection#uo-connectedtime) · [UO.DisconnectedTime](DE-UO-Topic-client-connection#uo-disconnectedtime) · [UO.GetPing](DE-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](DE-UO-Topic-client-connection#uo-checklag) · [UO.GameServerIPString](DE-UO-Topic-client-connection#uo-gameserveripstring) · [UO.ShardName](DE-UO-Topic-client-connection#uo-shardname) · [UO.ShardPath](DE-UO-Topic-client-connection#uo-shardpath) · [UO.GetCharsListForShard](DE-UO-Topic-client-connection#uo-getcharslistforshard) · [UO.Resend](DE-UO-Topic-client-connection#uo-resend) · [UO.CloseUO](DE-UO-Topic-client-connection#uo-closeuo)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Connected

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-client-connection#uo-connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-client-connection#uo-gameserveripstring)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

## Vollständige Befehlsreferenz

---

<a name="uo-checklag"></a>
## UO.CheckLag

[Українська](UO-Topic-client-connection#uo-checklag) · [Русский](RU-UO-Topic-client-connection#uo-checklag) · [English](EN-UO-Topic-client-connection#uo-checklag) · [Deutsch](DE-UO-Topic-client-connection#uo-checklag) · [Français](FR-UO-Topic-client-connection#uo-checklag) · [Italiano](IT-UO-Topic-client-connection#uo-checklag) · [Español](ES-UO-Topic-client-connection#uo-checklag) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-checklag) · [日本語](JA-UO-Topic-client-connection#uo-checklag) · [한국어](KO-UO-Topic-client-connection#uo-checklag)

<a name="uo-checklag-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Überprüft, ob innerhalb der vorgegebenen Zeit eine neue Antwort vom Spieleserver empfangen wurde. Praktisch, bevor das Skript nach einer Netzwerkverzögerung fortgesetzt wird.

<a name="uo-checklag-parameter"></a>
### Parameter

- `timeout` – Timeout / timeoutMS – Wartezeit für einen Versuch in Millisekunden, konvertiert in int. Ein negativer Wert ist auf Null begrenzt. Mit 0 kann die Anfrage gesendet werden, es wird jedoch keine Antwort erwartet; Es ist keine unendliche Auszeit.
- `timeoutMS` – Timeout / timeoutMS – Wartezeit für einen Versuch in Millisekunden, konvertiert in int. Ein negativer Wert ist auf Null begrenzt. Mit 0 kann die Anfrage gesendet werden, es wird jedoch keine Antwort erwartet; Es ist keine unendliche Auszeit.
- `retries` – Wiederholungen – Gesamtzahl der Versuche, nicht die Zahl der zusätzlichen Wiederholungen. Konvertiert in int und ist von unten auf eins begrenzt. Zum Beispiel (250, 3) – bis zu drei Versuche bei 250 ms; eine erfolgreiche Antwort schließt die Prüfung vorzeitig ab.

<a name="uo-checklag-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – neue Antwort empfangen; 0 (Bedingung nicht erfüllt) – die Anfrage ist nicht möglich oder die Frist ist abgelaufen. Einzelparameterregistrierung object? gibt tatsächlich dieses int zurück. Dabei handelt es sich nicht um den Ping-Wert oder die Anzahl der Versuche.

<a name="uo-checklag-verhalten"></a>
### Verhalten

- CheckLag() unternimmt einen Versuch und wartet bis zu 10000 ms. CheckLag(timeoutMS) – ein Versuch mit der angegebenen Erwartung. CheckLag(Timeout, Wiederholungen) wiederholt die Prüfung, bis sie erfolgreich ist oder die Gesamtzahl der Versuche erschöpft ist.
- Durch Warten wird das aufrufende Skript verzögert, anstatt die Spielaktion zu bestätigen. Der Befehl stellt keine erneute Verbindung her und ändert die Netzwerkeinstellungen nicht. Der Server antwortet möglicherweise nicht auf Echo: Ein Fehler allein beweist nicht, dass die Verbindung unterbrochen wurde. Der Zeitpunkt hängt auch von der Ablaufplanung ab; Rufen Sie nicht für jeden Frame eine aktive Prüfung auf. Das Anhalten des Skripts unterbricht die Wartezeit.
- [UO.GetPing](DE-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](DE-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](DE-UO-Topic-client-connection#uo-isonline)

<a name="uo-checklag-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-checklag-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="uo-checklag-1-checklag--1--direktes-skript"></a>
#### 1. CheckLag – 1 – direktes Skript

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

<a name="uo-checklag-2-checklag--2--skriptfunktion"></a>
#### 2. CheckLag — 2 — Skriptfunktion

**Parameter und Ablauf:**

- 250 – Warten auf einen Versuch, 3 – Gesamtzahl der Versuche. Bei Erfolg werden keine weiteren Versuche unternommen; mit 0 wird das Skript nicht fortgesetzt. Dies ist keine 250 ms-Ping-Messung oder drei zusätzliche Wiederholungen.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-checklag-3-checklag--3--szenarioklasse"></a>
#### 3. CheckLag – 3 – Szenarioklasse

**Parameter und Ablauf:**

- CanContinue(timeoutMs, Versuche) prüft zuerst UO.IsOnline, dann die neueste Antwort. false und 0 sind für dieses Prädikat äquivalent. 500 ms und 2 Versuche werden separat angegeben; Die Funktion löst keine automatische Wiederverbindung aus.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-checklag-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](DE-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](DE-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**Parameter:** `timeoutMS` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](DE-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**Parameter:** `timeout` (Any), `retries` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](DE-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](DE-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeuo"></a>
## UO.CloseUO

[Українська](UO-Topic-client-connection#uo-closeuo) · [Русский](RU-UO-Topic-client-connection#uo-closeuo) · [English](EN-UO-Topic-client-connection#uo-closeuo) · [Deutsch](DE-UO-Topic-client-connection#uo-closeuo) · [Français](FR-UO-Topic-client-connection#uo-closeuo) · [Italiano](IT-UO-Topic-client-connection#uo-closeuo) · [Español](ES-UO-Topic-client-connection#uo-closeuo) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-closeuo) · [日本語](JA-UO-Topic-client-connection#uo-closeuo) · [한국어](KO-UO-Topic-client-connection#uo-closeuo)

<a name="uo-closeuo-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseUO();
```

Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.

<a name="uo-closeuo-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-closeuo-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-closeuo-verhalten"></a>
### Verhalten

- CloseUO wird an dieselbe Bridge gesendet.CloseHandle. Exit wird im Spielthread ausgeführt; Wenn Client.Game fehlt, gibt es keine Aktion. Der Befehl ist kein Herunterfahren eines separaten Gumps.

<a name="uo-closeuo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-closeuo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="uo-closeuo-1-client-beenden--direktes-skript"></a>
#### 1. Client beenden – Direktes Skript

**Parameter und Ablauf:**

- Der Aufruf fordert die Beendigung der Clientanwendung an.

```csharp
UO.CloseUO();
```

<a name="uo-closeuo-2-explizite-beendigungsbedingung--skriptfunktion"></a>
#### 2. Explizite Beendigungsbedingung – Skriptfunktion

**Parameter und Ablauf:**

- Das Beispiel zeigt einen kontrollierten Zustand; Der Wert 0 hält den Client geöffnet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeuo-3-abschlussprozedur--skriptklasse"></a>
#### 3. Abschlussprozedur – Skriptklasse

**Parameter und Ablauf:**

- Ein vollständig deklarierter Helfer ermöglicht die explizite Exit-Aktivierung.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeuo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](DE-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connect"></a>
## UO.Connect

[Українська](UO-Topic-client-connection#uo-connect) · [Русский](RU-UO-Topic-client-connection#uo-connect) · [English](EN-UO-Topic-client-connection#uo-connect) · [Deutsch](DE-UO-Topic-client-connection#uo-connect) · [Français](FR-UO-Topic-client-connection#uo-connect) · [Italiano](IT-UO-Topic-client-connection#uo-connect) · [Español](ES-UO-Topic-client-connection#uo-connect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connect) · [日本語](JA-UO-Topic-client-connection#uo-connect) · [한국어](KO-UO-Topic-client-connection#uo-connect)

<a name="uo-connect-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Connect();
```

Fordert eine Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.

<a name="uo-connect-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-connect-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-connect-verhalten"></a>
### Verhalten

- Ruft in einer Managersitzung SessionControl.RequestConnect auf. Im Standalone-Client bleibt die aktive/vorbereitete Verbindung unverändert.
- Für GameScene ist eine gespeicherte Wiederverbindung geplant, um die Szene während der Aktualisierung nicht zu verändern. In LoginScene werden das aktuelle Konto und das gespeicherte Passwort verwendet, Reconnect aktiviert und Connect mit dem gespeicherten Shard/Charakter aufgerufen, auch wenn die automatische Reconnect-Funktion deaktiviert ist.
- Das Team wartet nicht darauf, die Welt zu betreten. Überprüfen Sie UO.Connected nach einer separaten Wartezeit, ob für weitere Aktionen eine Verbindung erforderlich ist.

<a name="uo-connect-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-connect-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

<a name="uo-connect-1-connect--direktes-skript"></a>
#### 1. Connect – direktes Skript

**Parameter und Ablauf:**

- Durch den Anruf wird lediglich eine Verbindung aufgebaut.

```csharp
UO.Connect();
```

<a name="uo-connect-2-verbinden-wenn-keine-verbindung-besteht--skriptfunktion"></a>
#### 2. Verbinden, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Durch die Überprüfung kann eine erneute Anfrage vermieden werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connect-3-status-später-prüfen--skriptklasse"></a>
#### 3. Status später prüfen – Skriptklasse

**Parameter und Ablauf:**

- Das Warten von 1000 ms garantiert keinen Eintritt; Die Ausgabe zeigt das tatsächliche aktuelle Flag.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connect-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-connect-uoconnect--uoconnect"></a>
#### `UO.Connect()` — `UO.Connect()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](DE-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connected"></a>
## UO.Connected

[Українська](UO-Topic-client-connection#uo-connected) · [Русский](RU-UO-Topic-client-connection#uo-connected) · [English](EN-UO-Topic-client-connection#uo-connected) · [Deutsch](DE-UO-Topic-client-connection#uo-connected) · [Français](FR-UO-Topic-client-connection#uo-connected) · [Italiano](IT-UO-Topic-client-connection#uo-connected) · [Español](ES-UO-Topic-client-connection#uo-connected) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connected) · [日本語](JA-UO-Topic-client-connection#uo-connected) · [한국어](KO-UO-Topic-client-connection#uo-connected)

<a name="uo-connected-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Connected();
```

Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.

<a name="uo-connected-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-connected-rückgabewert"></a>
### Rückgabewert

int. 1 - es gibt gleichzeitig einen Spieler, eine geladene Karte und einen aktiven Spielsockel; sonst 0. Ein geöffnetes Client-Fenster, eine Zeichenliste oder eine TCP-Verbindung in der Anmeldephase bedeuten nicht 1. Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Ergebnis prüfen != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-connected-verhalten"></a>
### Verhalten

- Es gibt keine Parameter: serial, type, Charaktername und IP können nicht übertragen werden. UO.Online(), UO.Connected() und UO.IsOnline() überprüfen dasselbe. Dies ist der Status des jeweiligen Sitzungseigentümers, nicht eines anderen Managerprofils.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="uo-connected-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-connected-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connected-1-führe-die-spielfertigkeit-nicht-offline-aus--direktes-skript"></a>
#### 1. Führe die Spielfertigkeit nicht offline aus – direktes Skript

**Parameter und Ablauf:**

- false entspricht 0. Return beendet Main zu UseSkill. Verstecken ist der einzige Parameter von UseSkill, dem Namen der Fertigkeit. Bei 1 fordert das Skript nur zur Nutzung des Skills auf; Das Ergebnis hängt vom Status des Charakters und des Servers ab.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-2-verbindung-anfordern-wenn-keine-verbindung-besteht--skriptfunktion"></a>
#### 2. Verbindung anfordern, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Beim Vergleich mit 0 wird die aktuelle Verbindung überprüft, nicht die Einstellung für die automatische Wiederverbindung. Connect ohne Argumente verwendet die gespeicherten Einstellungen und wartet nicht, bis die Anmeldung abgeschlossen ist. Das Wiederholen eines Befehls während einer bereits gestarteten Anmeldung sollte keine zweite Sitzung erzeugen.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-3-warten-sie-bis-die-welt-mit-zeitlimit-bereit-ist--szenarioklasse"></a>
#### 3. Warten Sie, bis die Welt mit Zeitlimit bereit ist – Szenarioklasse

**Parameter und Ablauf:**

- WaitForWorld(timeoutMs) ist eine vollständig angezeigte benutzerdefinierte Funktion, kein integrierter Befehl. 5000 – Budget in ms, UO.Wait(50) – Prüfintervall. Ein negativer Wert ergibt false; 0 erlaubt nur eine vorgefertigte Welt. Timer misst Sekunden, daher wird die Differenz mit 1000 multipliziert. Autopause muss vorher ausgeschaltet werden, andernfalls wird Main beendet. Die Funktion ruft Connect nicht auf und bricht die gestartete Eingabe nicht ab, wenn die Zeit abgelaufen ist.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connected-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-connected-uoconnected--uoconnected"></a>
#### `UO.Connected()` — `UO.Connected()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connectedtime"></a>
## UO.ConnectedTime

[Українська](UO-Topic-client-connection#uo-connectedtime) · [Русский](RU-UO-Topic-client-connection#uo-connectedtime) · [English](EN-UO-Topic-client-connection#uo-connectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-connectedtime) · [Français](FR-UO-Topic-client-connection#uo-connectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-connectedtime) · [Español](ES-UO-Topic-client-connection#uo-connectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connectedtime) · [日本語](JA-UO-Topic-client-connection#uo-connectedtime) · [한국어](KO-UO-Topic-client-connection#uo-connectedtime)

<a name="uo-connectedtime-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ConnectedTime();
```

Gibt den Kalenderstempel des letzten erfolgreichen Eintritts des Charakters in die Welt zurück. Hilft Ihnen zu verstehen, ob sich die Verbindung während des Wartens oder Anhaltens geändert hat, bevor Sie mit der gleichen Aufgabe fortfahren.

<a name="uo-connectedtime-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-connectedtime-rückgabewert"></a>
### Rückgabewert

double: Anzahl der Tage von 1899-12-30, Bruchteil – Tageszeit (OLE Automatisierungsdatum). 0 bedeutet, dass dieser Sitzungsbesitzer die Welt noch nicht betreten hat. Nach dem Trennen bleibt die letzte Eingabemarke erhalten. Es ist nicht bool oder die Dauer in Sekunden.

<a name="uo-connectedtime-verhalten"></a>
### Verhalten

- Es gibt keine Argumente. Der Verlauf ist für Skripte desselben Sitzungseigentümers gleich: Spätes Starten, Anhalten und Schließen IDE ändern die Markierungen nicht. Ein neuer Sitzungsprozess beginnt eine neue Geschichte; Es handelt sich nicht um ein Protokoll aller Verbindungen.
- Ein fehlgeschlagener Anmeldeversuch, ohne dass der Charakter in der Welt erscheint, gilt nicht als erfolgreiche Anmeldung. Wiederholte Offline-Prüfungen verändern die Abschaltzeit nicht. Verwenden Sie für den aktuellen Status UO.Connected() anstelle eines Datums ungleich Null.
- Die Uhren werden von der lokalen Uhr des Computers übernommen. Die Differenz multipliziert mit 86400 ergibt Kalendersekunden; Das Ändern der Uhr/Zeitzone kann die Ergebnisse verfälschen. Verwenden Sie für Zeitüberschreitungen den monotonen Timer(). Einzelne Aufrufe bilden keinen atomaren Snapshot; Die gleiche Markierung ist keine eindeutige ID-Verbindung.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="uo-connectedtime-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-connectedtime-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connectedtime-1-fordern-sie-den-allerersten-input-an--direktskript"></a>
#### 1. Fordern Sie den allerersten Input an – Direktskript

**Parameter und Ablauf:**

- 0 prüft, ob in diesem bestimmten Prozess keine Eingaben vorliegen. Connect verwendet das gespeicherte Profil und fragt nur nach einer Anmeldung. In diesem Beispiel wird eine bereits beendete Verbindung absichtlich nicht wiederhergestellt.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-2-erwartetes-ziel-nach-neuer-anmeldung-zurücksetzen--skriptfunktion"></a>
#### 2. Erwartetes Ziel nach neuer Anmeldung zurücksetzen – Skriptfunktion

**Parameter und Ablauf:**

- 30.0 – Überwachung des Budgets in Timer-Sekunden; 250 – Intervall UO.Wait in ms. Nach dem Ändern der Eingabemarkierung löscht CancelWaitTarget das vorherige verzögerte Ziel. Erfolgt keine neue Eingabe, endet die Schleife ohne diese Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-3-testen-sie-die-verbindung-bevor-sie-fortfahren--skriptklasse"></a>
#### 3. Testen Sie die Verbindung, bevor Sie fortfahren – Skriptklasse

**Parameter und Ablauf:**

- SameConnection(Anmeldung) gibt bool zurück. Wir speichern die Markierung, warten 500 ms und verbieten dann die Fortsetzung, wenn keine Verbindung besteht oder sich die Eingabe ändert. Dies ist ein erneuter Test und keine Garantie für die zukünftige Serververfügbarkeit.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connectedtime-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](DE-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnect"></a>
## UO.Disconnect

[Українська](UO-Topic-client-connection#uo-disconnect) · [Русский](RU-UO-Topic-client-connection#uo-disconnect) · [English](EN-UO-Topic-client-connection#uo-disconnect) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnect) · [Français](FR-UO-Topic-client-connection#uo-disconnect) · [Italiano](IT-UO-Topic-client-connection#uo-disconnect) · [Español](ES-UO-Topic-client-connection#uo-disconnect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnect) · [日本語](JA-UO-Topic-client-connection#uo-disconnect) · [한국어](KO-UO-Topic-client-connection#uo-disconnect)

<a name="uo-disconnect-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Disconnect();
```

Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute Verbindung vor.

<a name="uo-disconnect-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-disconnect-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-disconnect-verhalten"></a>
### Verhalten

- Wenn die automatische Wiederverbindung deaktiviert ist, speichert BeginScriptControlledDisconnect den Anruf des Mitarbeiters für später UO.Connect. Die Managersitzung erhält RequestDisconnect.
- Der eigenständige Client ruft Socket.Disconnect und PrepareForReconnect auf. Wenn die globale Wiederverbindung aktiviert ist, wird der gespeicherte Szenenübergang explizit geplant. In LoginScene wird das Popup gelöscht und Main zurückgegeben.
- Die Rückgabe von void meldet nicht das Ergebnis der erneuten Verbindung. Der Verbindungsstatus wird separat ausgelesen; Die Einstellungen für die automatische Wiederverbindung können eine neue Anmeldung initiieren.

<a name="uo-disconnect-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-disconnect-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

<a name="uo-disconnect-1-sitzung-trennen--direktes-skript"></a>
#### 1. Sitzung trennen – direktes Skript

**Parameter und Ablauf:**

- Der Befehl bricht sowohl den aktiven als auch den installierten Transport ab.

```csharp
UO.Disconnect();
```

<a name="uo-disconnect-2-explizite-wiederverbindung--skriptfunktion"></a>
#### 2. Explizite Wiederverbindung – Skriptfunktion

**Parameter und Ablauf:**

- Wenn AR deaktiviert ist, kann der anrufende Mitarbeiter Connect selbst erreichen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-disconnect-3-nur-verbundene-sitzung-deaktivieren--skriptklasse"></a>
#### 3. Nur verbundene Sitzung deaktivieren – Skriptklasse

**Parameter und Ablauf:**

- Die Bedingung verwendet ein lokales Flag für die aktuelle Sitzung.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnect-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-disconnect-uodisconnect--uodisconnect"></a>
#### `UO.Disconnect()` — `UO.Disconnect()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](DE-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnectedtime"></a>
## UO.DisconnectedTime

[Українська](UO-Topic-client-connection#uo-disconnectedtime) · [Русский](RU-UO-Topic-client-connection#uo-disconnectedtime) · [English](EN-UO-Topic-client-connection#uo-disconnectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnectedtime) · [Français](FR-UO-Topic-client-connection#uo-disconnectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-disconnectedtime) · [Español](ES-UO-Topic-client-connection#uo-disconnectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime) · [日本語](JA-UO-Topic-client-connection#uo-disconnectedtime) · [한국어](KO-UO-Topic-client-connection#uo-disconnectedtime)

<a name="uo-disconnectedtime-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.DisconnectedTime();
```

Gibt den Kalenderstempel des letzten Verbindungsabbruchs zum Spiel zurück. Es wird benötigt, um eine Unterbrechung zu diagnostizieren und die Dauer einer hergestellten Verbindung abzuschätzen, und nicht, um die Anzahl der Anmeldeversuche zu bestimmen.

<a name="uo-disconnectedtime-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-disconnectedtime-rückgabewert"></a>
### Rückgabewert

double: Anzahl der Tage von 1899-12-30 mit Bruchteil des Tages. Nach der Pause – der Zeitpunkt, zu dem der Kunde den Ausfall bemerkt hat; vor der ersten Pause ist der Zeitpunkt, zu dem der Sitzungseigentümer erstellt wurde. Dies ist kein Offline-Flag und keine Millisekunden.

<a name="uo-disconnectedtime-verhalten"></a>
### Verhalten

- Es gibt keine Argumente. Der Verlauf ist für Skripte desselben Sitzungseigentümers gleich: Spätes Starten, Anhalten und Schließen IDE ändern die Markierungen nicht. Ein neuer Sitzungsprozess beginnt eine neue Geschichte; Es handelt sich nicht um ein Protokoll aller Verbindungen.
- Ein fehlgeschlagener Anmeldeversuch, ohne dass der Charakter in der Welt erscheint, gilt nicht als erfolgreiche Anmeldung. Wiederholte Offline-Prüfungen verändern die Abschaltzeit nicht. Verwenden Sie für den aktuellen Status UO.Connected() anstelle eines Datums ungleich Null.
- Die Uhren werden von der lokalen Uhr des Computers übernommen. Die Differenz multipliziert mit 86400 ergibt Kalendersekunden; Das Ändern der Uhr/Zeitzone kann die Ergebnisse verfälschen. Verwenden Sie für Zeitüberschreitungen den monotonen Timer(). Einzelne Aufrufe bilden keinen atomaren Snapshot; Die gleiche Markierung ist keine eindeutige ID-Verbindung.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="uo-disconnectedtime-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-disconnectedtime-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-disconnectedtime-1-schätzen-sie-die-dauer-einer-abgeschlossenen-verbindung--direktes-skript"></a>
#### 1. Schätzen Sie die Dauer einer abgeschlossenen Verbindung – direktes Skript

**Parameter und Ablauf:**

- CompletedConnectionSeconds() gibt Sekunden zurück oder -1, wenn keine abgeschlossene Verbindung besteht oder sich die Eingabe zwischen den Lesevorgängen geändert hat. 86400 – Sekunden pro Tag. Nur das letzte Eingabe-/Unterbrechungspaar wird neu berechnet; Die Funktion fasst nicht den Verlauf aller Sitzungen zusammen.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-2-login-nach-kurzer-wartezeit-offline-anfordern--script-funktion"></a>
#### 2. Login nach kurzer Wartezeit offline anfordern – Script-Funktion

**Parameter und Ablauf:**

- Wenn die automatische Pause aktiviert ist, wird dieser Controller sofort beendet; Um offline arbeiten zu können, muss es vorher ausgeschaltet werden. Nach UO.Wait(1000) offline und der vorherigen Pausenmarke werden erneut überprüft. Connect garantiert keinen Erfolg und ersetzt nicht die Einstellung für die automatische Wiederverbindung.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-3-beachten-sie-die-unterbrechung-zwischen-den-prüfungen--skriptklasse"></a>
#### 3. Beachten Sie die Unterbrechung zwischen den Prüfungen – Skriptklasse

**Parameter und Ablauf:**

- Der Vergleich mit previousLoss stellt einen Break Even fest, nachdem bereits ein Wiedereintritt stattgefunden hat. 30 Sekunden begrenzen die Überwachung, während das Skript ausgeführt wird, WaitAsync(250) gibt den Thread zwischen Überprüfungen frei. Mehrere Unterbrechungen können zu einer Benachrichtigung zusammengefasst werden.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnectedtime-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-disconnectedtime-uodisconnectedtime--uodisconnectedtime"></a>
#### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](DE-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gameserveripstring"></a>
## UO.GameServerIPString

[Українська](UO-Topic-client-connection#uo-gameserveripstring) · [Русский](RU-UO-Topic-client-connection#uo-gameserveripstring) · [English](EN-UO-Topic-client-connection#uo-gameserveripstring) · [Deutsch](DE-UO-Topic-client-connection#uo-gameserveripstring) · [Français](FR-UO-Topic-client-connection#uo-gameserveripstring) · [Italiano](IT-UO-Topic-client-connection#uo-gameserveripstring) · [Español](ES-UO-Topic-client-connection#uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring) · [日本語](JA-UO-Topic-client-connection#uo-gameserveripstring) · [한국어](KO-UO-Topic-client-connection#uo-gameserveripstring)

<a name="uo-gameserveripstring-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GameServerIPString();
```

Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.

<a name="uo-gameserveripstring-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-gameserveripstring-rückgabewert"></a>
### Rückgabewert

string – Settings.GlobalSettings.IP oder eine leere Zeichenfolge, wenn kein Wert vorhanden ist.

<a name="uo-gameserveripstring-verhalten"></a>
### Verhalten

- GameServerAddress in der aktuellen Bridge liest die globale Einstellung IP. Hierbei handelt es sich weder um eine DNS/Netzwerk-Anfrage, noch wird die Adresse des tatsächlichen Peers überprüft. Eine Managersitzung kann über eigene Verbindungsparameter verfügen.

<a name="uo-gameserveripstring-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gameserveripstring-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gameserveripstring-1-adresse-lesen---direktes-skript"></a>
#### 1. Adresse lesen - direktes Skript

**Parameter und Ablauf:**

- Die aktuelle globale Einstellung IP wird zurückgegeben.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="uo-gameserveripstring-2-auf-leere-adresse-prüfen--skriptfunktion"></a>
#### 2. Auf leere Adresse prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Ein leerer Wert weist auf keine Konfiguration und keinen gemessenen Netzwerkfehler hin.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gameserveripstring-3-snapshot-speichern--skriptklasse"></a>
#### 3. Snapshot speichern – Skriptklasse

**Parameter und Ablauf:**

- Die Variable speichert die beim ersten Aufruf erhaltene Zeichenfolge.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gameserveripstring-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](DE-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcharslistforshard"></a>
## UO.GetCharsListForShard

[Українська](UO-Topic-client-connection#uo-getcharslistforshard) · [Русский](RU-UO-Topic-client-connection#uo-getcharslistforshard) · [English](EN-UO-Topic-client-connection#uo-getcharslistforshard) · [Deutsch](DE-UO-Topic-client-connection#uo-getcharslistforshard) · [Français](FR-UO-Topic-client-connection#uo-getcharslistforshard) · [Italiano](IT-UO-Topic-client-connection#uo-getcharslistforshard) · [Español](ES-UO-Topic-client-connection#uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getcharslistforshard) · [日本語](JA-UO-Topic-client-connection#uo-getcharslistforshard) · [한국어](KO-UO-Topic-client-connection#uo-getcharslistforshard)

<a name="uo-getcharslistforshard-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetCharsListForShard();
```

Gibt die Charakternamen des aktuellen Shards zurück, die dem Client bekannt sind.

<a name="uo-getcharslistforshard-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getcharslistforshard-rückgabewert"></a>
### Rückgabewert

Array von Strings. Es sind keine Namen bekannt und das aktuelle Zeichen ist ein leeres Array.

<a name="uo-getcharslistforshard-verhalten"></a>
### Verhalten

- Die Manager-Sitzung lautet SessionControl.Characters. Im Standalone-Modus wird LastCharacterManager zuerst für Konto/Server verwendet; wenn die Liste leer ist, lesen Sie LoginScene.Zeichen ohne leere Namen; dann wird der aktuelle Player.Name als einziges Element verwendet.
- Dies sind lokal bekannte Namen; Der Befehl fordert keine vollständige Liste vom Server an und garantiert nicht die Aktualität des Caches.

<a name="uo-getcharslistforshard-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getcharslistforshard-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcharslistforshard-1-drucknamen---direktes-skript"></a>
#### 1. Drucknamen - direktes Skript

**Parameter und Ablauf:**

- Die Schleife arbeitet mit einem tatsächlichen Array bekannter Namen.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcharslistforshard-2-bekannter-vorname--skriptfunktion"></a>
#### 2. Bekannter Vorname – Skriptfunktion

**Parameter und Ablauf:**

- Der Index 0 wird nur für ein nicht leeres Array verwendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcharslistforshard-3-anzahl-der-namen--skriptklasse"></a>
#### 3. Anzahl der Namen – Skriptklasse

**Parameter und Ablauf:**

- Die Listengröße gibt nicht die Anzahl der Kontoslots auf dem Server an.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcharslistforshard-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](DE-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getping"></a>
## UO.GetPing

[Українська](UO-Topic-client-connection#uo-getping) · [Русский](RU-UO-Topic-client-connection#uo-getping) · [English](EN-UO-Topic-client-connection#uo-getping) · [Deutsch](DE-UO-Topic-client-connection#uo-getping) · [Français](FR-UO-Topic-client-connection#uo-getping) · [Italiano](IT-UO-Topic-client-connection#uo-getping) · [Español](ES-UO-Topic-client-connection#uo-getping) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getping) · [日本語](JA-UO-Topic-client-connection#uo-getping) · [한국어](KO-UO-Topic-client-connection#uo-getping)

<a name="uo-getping-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Liest die Antwortverzögerung des Spielservers. Ohne Argument wird die letzte Dimension verwendet; mit einer Zeitüberschreitung fordert eine neue Antwort an.

<a name="uo-getping-parameter"></a>
### Parameter

- `timeout` – Timeout / timeoutMS – Wartezeit für einen Versuch in Millisekunden, konvertiert in int. Ein negativer Wert ist auf Null begrenzt. Mit 0 kann die Anfrage gesendet werden, es wird jedoch keine Antwort erwartet; Es ist keine unendliche Auszeit.

<a name="uo-getping-rückgabewert"></a>
### Rückgabewert

int, Millisekunden. Wert >= 0 – Messung; 0 ms sind ebenfalls akzeptabel. -1 – keine Messung: Bei einem Formular mit einem Argument wurde die Anfrage nicht abgeschlossen oder die Antwort kam nicht rechtzeitig an. Das ist NICHT bool; 0 kann nicht als Misserfolg und -1 als Erfolg gewertet werden.

<a name="uo-getping-verhalten"></a>
### Verhalten

- GetPing() sendet nichts und liest sofort das letzte ServerPing. Der alte Wert allein beweist nicht, dass die Verbindung jetzt funktioniert. Dies ist die letzte Serverechomessung, nicht der geglättete/Backup-TCP-Indikator-Ping und nicht der ICMP-Ping (Host). GetPing(Timeout) wartet auf eine neue Antwort und liest dann die letzte Servermessung.
- Durch Warten wird das aufrufende Skript verzögert, anstatt die Spielaktion zu bestätigen. Der Befehl stellt keine erneute Verbindung her und ändert die Netzwerkeinstellungen nicht. Der Server antwortet möglicherweise nicht auf Echo: Ein Fehler allein beweist nicht, dass die Verbindung unterbrochen wurde. Der Zeitpunkt hängt auch von der Ablaufplanung ab; Rufen Sie nicht für jeden Frame eine aktive Prüfung auf. Das Anhalten des Skripts unterbricht die Wartezeit.
- [UO.GetPing](DE-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](DE-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](DE-UO-Topic-client-connection#uo-isonline)

<a name="uo-getping-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getping-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="uo-getping-1-getping--1--direktes-skript"></a>
#### 1. GetPing – 1 – direktes Skript

**Parameter und Ablauf:**

- Cache ohne neue Netzwerkanfrage lesen. Das Beispiel wählt 50 oder 200 ms aus, um bei einem Schwellenwert von 250 ms auf das Skript selbst zu warten. Die unbekannte Dimension wird separat verarbeitet. Bei diesen Zahlen handelt es sich um eine Beispieleinstellung und nicht um einen universellen Servergrenzwert.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-2-getping--2--skriptfunktion"></a>
#### 2. GetPing — 2 — Skriptfunktion

**Parameter und Ablauf:**

- 1000 – maximale Wartezeit auf eine neue Antwort in Millisekunden. Bei -1 endet der Vorgang. Bei erfolgreicher Messung wird das Ausblenden angefordert; Eine Echoantwort ist kein Beweis für den erfolgreichen Einsatz der Fertigkeit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-3-getping--3--szenarioklasse"></a>
#### 3. GetPing – 3 – Szenarioklasse

**Parameter und Ablauf:**

- MeanPing(Samples, timeoutMs) vollständig angezeigt: 3 Versuche bei 500 ms; erfolglose Messungen werden aus der Mittelung ausgeschlossen. Wenn es keine erfolgreichen gibt, wird -1 zurückgegeben. Proben begrenzt auf 1–10; UO.Wait(100) reduziert die Anfragerate zwischen Versuchen.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getping-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](DE-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](DE-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Parameter:** `timeout` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](DE-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](DE-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isonline"></a>
## UO.IsOnline

[Українська](UO-Topic-client-connection#uo-isonline) · [Русский](RU-UO-Topic-client-connection#uo-isonline) · [English](EN-UO-Topic-client-connection#uo-isonline) · [Deutsch](DE-UO-Topic-client-connection#uo-isonline) · [Français](FR-UO-Topic-client-connection#uo-isonline) · [Italiano](IT-UO-Topic-client-connection#uo-isonline) · [Español](ES-UO-Topic-client-connection#uo-isonline) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-isonline) · [日本語](JA-UO-Topic-client-connection#uo-isonline) · [한국어](KO-UO-Topic-client-connection#uo-isonline)

<a name="uo-isonline-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsOnline();
```

Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.

<a name="uo-isonline-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-isonline-rückgabewert"></a>
### Rückgabewert

int. 1 - es gibt gleichzeitig einen Spieler, eine geladene Karte und einen aktiven Spielsockel; sonst 0. Ein geöffnetes Client-Fenster, eine Zeichenliste oder eine TCP-Verbindung in der Anmeldephase bedeuten nicht 1. Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Ergebnis prüfen != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isonline-verhalten"></a>
### Verhalten

- Es gibt keine Parameter: serial, type, Charaktername und IP können nicht übertragen werden. UO.Online(), UO.Connected() und UO.IsOnline() überprüfen dasselbe. Dies ist der Status des jeweiligen Sitzungseigentümers, nicht eines anderen Managerprofils.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="uo-isonline-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isonline-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="uo-isonline-1-führe-die-spielfertigkeit-nicht-offline-aus--direktes-skript"></a>
#### 1. Führe die Spielfertigkeit nicht offline aus – direktes Skript

**Parameter und Ablauf:**

- false entspricht 0. Return beendet Main zu UseSkill. Verstecken ist der einzige Parameter von UseSkill, dem Namen der Fertigkeit. Bei 1 fordert das Skript nur zur Nutzung des Skills auf; Das Ergebnis hängt vom Status des Charakters und des Servers ab.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-2-verbindung-anfordern-wenn-keine-verbindung-besteht--skriptfunktion"></a>
#### 2. Verbindung anfordern, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Beim Vergleich mit 0 wird die aktuelle Verbindung überprüft, nicht die Einstellung für die automatische Wiederverbindung. Connect ohne Argumente verwendet die gespeicherten Einstellungen und wartet nicht, bis die Anmeldung abgeschlossen ist. Das Wiederholen eines Befehls während einer bereits gestarteten Anmeldung sollte keine zweite Sitzung erzeugen.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-3-warten-sie-bis-die-welt-mit-zeitlimit-bereit-ist--szenarioklasse"></a>
#### 3. Warten Sie, bis die Welt mit Zeitlimit bereit ist – Szenarioklasse

**Parameter und Ablauf:**

- WaitForWorld(timeoutMs) ist eine vollständig angezeigte benutzerdefinierte Funktion, kein integrierter Befehl. 5000 – Budget in ms, UO.Wait(50) – Prüfintervall. Ein negativer Wert ergibt false; 0 erlaubt nur eine vorgefertigte Welt. Timer misst Sekunden, daher wird die Differenz mit 1000 multipliziert. Autopause muss vorher ausgeschaltet werden, andernfalls wird Main beendet. Die Funktion ruft Connect nicht auf und bricht die gestartete Eingabe nicht ab, wenn die Zeit abgelaufen ist.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isonline-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](DE-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-online"></a>
## UO.Online

[Українська](UO-Topic-client-connection#uo-online) · [Русский](RU-UO-Topic-client-connection#uo-online) · [English](EN-UO-Topic-client-connection#uo-online) · [Deutsch](DE-UO-Topic-client-connection#uo-online) · [Français](FR-UO-Topic-client-connection#uo-online) · [Italiano](IT-UO-Topic-client-connection#uo-online) · [Español](ES-UO-Topic-client-connection#uo-online) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-online) · [日本語](JA-UO-Topic-client-connection#uo-online) · [한국어](KO-UO-Topic-client-connection#uo-online)

<a name="uo-online-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Online();
```

Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.

<a name="uo-online-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-online-rückgabewert"></a>
### Rückgabewert

int. 1 - es gibt gleichzeitig einen Spieler, eine geladene Karte und einen aktiven Spielsockel; sonst 0. Ein geöffnetes Client-Fenster, eine Zeichenliste oder eine TCP-Verbindung in der Anmeldephase bedeuten nicht 1. Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Ergebnis prüfen != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-online-verhalten"></a>
### Verhalten

- Es gibt keine Parameter: serial, type, Charaktername und IP können nicht übertragen werden. UO.Online(), UO.Connected() und UO.IsOnline() überprüfen dasselbe. Dies ist der Status des jeweiligen Sitzungseigentümers, nicht eines anderen Managerprofils.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="uo-online-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-online-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="uo-online-1-führe-die-spielfertigkeit-nicht-offline-aus--direktes-skript"></a>
#### 1. Führe die Spielfertigkeit nicht offline aus – direktes Skript

**Parameter und Ablauf:**

- false entspricht 0. Return beendet Main zu UseSkill. Verstecken ist der einzige Parameter von UseSkill, dem Namen der Fertigkeit. Bei 1 fordert das Skript nur zur Nutzung des Skills auf; Das Ergebnis hängt vom Status des Charakters und des Servers ab.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-2-verbindung-anfordern-wenn-keine-verbindung-besteht--skriptfunktion"></a>
#### 2. Verbindung anfordern, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Beim Vergleich mit 0 wird die aktuelle Verbindung überprüft, nicht die Einstellung für die automatische Wiederverbindung. Connect ohne Argumente verwendet die gespeicherten Einstellungen und wartet nicht, bis die Anmeldung abgeschlossen ist. Das Wiederholen eines Befehls während einer bereits gestarteten Anmeldung sollte keine zweite Sitzung erzeugen.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-3-warten-sie-bis-die-welt-mit-zeitlimit-bereit-ist--szenarioklasse"></a>
#### 3. Warten Sie, bis die Welt mit Zeitlimit bereit ist – Szenarioklasse

**Parameter und Ablauf:**

- WaitForWorld(timeoutMs) ist eine vollständig angezeigte benutzerdefinierte Funktion, kein integrierter Befehl. 5000 – Budget in ms, UO.Wait(50) – Prüfintervall. Ein negativer Wert ergibt false; 0 erlaubt nur eine vorgefertigte Welt. Timer misst Sekunden, daher wird die Differenz mit 1000 multipliziert. Autopause muss vorher ausgeschaltet werden, andernfalls wird Main beendet. Die Funktion ruft Connect nicht auf und bricht die gestartete Eingabe nicht ab, wenn die Zeit abgelaufen ist.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-online-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](Runtime-Helpers-C.md#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resend"></a>
## UO.Resend

[Українська](UO-Topic-client-connection#uo-resend) · [Русский](RU-UO-Topic-client-connection#uo-resend) · [English](EN-UO-Topic-client-connection#uo-resend) · [Deutsch](DE-UO-Topic-client-connection#uo-resend) · [Français](FR-UO-Topic-client-connection#uo-resend) · [Italiano](IT-UO-Topic-client-connection#uo-resend) · [Español](ES-UO-Topic-client-connection#uo-resend) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-resend) · [日本語](JA-UO-Topic-client-connection#uo-resend) · [한국어](KO-UO-Topic-client-connection#uo-resend)

<a name="uo-resend-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Resend();
```

Sendet eine Anfrage zur Neusynchronisierung der Welt.

<a name="uo-resend-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-resend-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-resend-verhalten"></a>
### Verhalten

- Resync sendet NetClient.Socket.Send_Resync im Spielthread. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="uo-resend-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-resend-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

<a name="uo-resend-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sendet eine Anfrage zur Neusynchronisierung der Welt.

```csharp
UO.Resend();
```

<a name="uo-resend-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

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

<a name="uo-resend-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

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
<a name="uo-resend-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-resend-uoresend--uoresend"></a>
#### `UO.Resend()` — `UO.Resend()`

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

---

<a name="uo-shardname"></a>
## UO.ShardName

[Українська](UO-Topic-client-connection#uo-shardname) · [Русский](RU-UO-Topic-client-connection#uo-shardname) · [English](EN-UO-Topic-client-connection#uo-shardname) · [Deutsch](DE-UO-Topic-client-connection#uo-shardname) · [Français](FR-UO-Topic-client-connection#uo-shardname) · [Italiano](IT-UO-Topic-client-connection#uo-shardname) · [Español](ES-UO-Topic-client-connection#uo-shardname) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardname) · [日本語](JA-UO-Topic-client-connection#uo-shardname) · [한국어](KO-UO-Topic-client-connection#uo-shardname)

<a name="uo-shardname-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ShardName();
```

Liest den Shard-Namen.

<a name="uo-shardname-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-shardname-rückgabewert"></a>
### Rückgabewert

string – Text des Bridge-Feldes.ShardName; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Verbindungszeichen und kein numerisches ID.

<a name="uo-shardname-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility gibt Bridge.ShardName zurück, ohne das Profil oder die Serverauswahl zu ändern.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-shardname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-shardname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardname-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Shard-Namen.

```csharp
var value = UO.ShardName();
UO.Print(value);
```

<a name="uo-shardname-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility gibt Bridge.ShardName zurück, ohne das Profil oder die Serverauswahl zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardname-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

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
        var before = UO.ShardName();
        UO.Wait(500);
        var after = UO.ShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-shardname-uoshardname--uoshardname"></a>
#### `UO.ShardName()` — `UO.ShardName()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-9ecd8c4659ef2bff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](DE-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardpath"></a>
## UO.ShardPath

[Українська](UO-Topic-client-connection#uo-shardpath) · [Русский](RU-UO-Topic-client-connection#uo-shardpath) · [English](EN-UO-Topic-client-connection#uo-shardpath) · [Deutsch](DE-UO-Topic-client-connection#uo-shardpath) · [Français](FR-UO-Topic-client-connection#uo-shardpath) · [Italiano](IT-UO-Topic-client-connection#uo-shardpath) · [Español](ES-UO-Topic-client-connection#uo-shardpath) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardpath) · [日本語](JA-UO-Topic-client-connection#uo-shardpath) · [한국어](KO-UO-Topic-client-connection#uo-shardpath)

<a name="uo-shardpath-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ShardPath();
```

Liest den Pfad des aktuellen Profils.

<a name="uo-shardpath-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-shardpath-rückgabewert"></a>
### Rückgabewert

string – Text des Bridge-Feldes.CurrentProfilePath; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Verbindungszeichen und kein numerisches ID.

<a name="uo-shardpath-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility gibt Bridge.CurrentProfilePath zurück, ohne das Profil oder die Serverauswahl zu ändern.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-shardpath-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-shardpath-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ShardPath();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardpath-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Pfad des aktuellen Profils.

```csharp
var value = UO.ShardPath();
UO.Print(value);
```

<a name="uo-shardpath-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility gibt Bridge.CurrentProfilePath zurück, ohne das Profil oder die Serverauswahl zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardPath();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardpath-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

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
        var before = UO.ShardPath();
        UO.Wait(500);
        var after = UO.ShardPath();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardpath-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-shardpath-uoshardpath--uoshardpath"></a>
#### `UO.ShardPath()` — `UO.ShardPath()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-c573b56e1240b078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](DE-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
