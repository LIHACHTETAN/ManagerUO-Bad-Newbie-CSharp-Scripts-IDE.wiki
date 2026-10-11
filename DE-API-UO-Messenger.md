[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.Messenger(object? arg0);
```

Erstellt ein Objekt für Textbenachrichtigungen und den Empfang von Telegram-, Discord- oder Viber-Nachrichten. Beispielsweise könnte das Skript das Ende der Ressourcensammlung signalisieren oder nach einer Stoppanforderung eines vorab festgelegten Benutzers suchen. Durch das Erstellen eines Objekts wird der Bot noch nicht verbunden und es wird nichts gesendet.

## Parameter

- `provider` - string: „Telegram“, „Discord“ oder „Viber“; Der Fall ist nicht wichtig. Andere Werte verursachen einen Fehler.

## Rückgabewert

Objekt Messenger. Dies ist nicht bool und nicht ID. ID Nachrichten, Absender und Chats in diesem Objekt sind immer string: mit Strings vergleichen, nicht über Convert.ToInt32/Convert.ToDouble konvertieren.

## Verhalten

- `Provider() → string`; `Connected() → 1/0` (true/false): Anbieter und Ergebnis der letzten Autorisierungsprüfung. Connected garantiert derzeit keine Internetverfügbarkeit.
- `Connect(token) → null`: prüft den Bot-Token; `ConnectFromFile(path) → null`: Liest UTF-8-Token aus der Datei bis zu 1024 Bytes. Der relative Pfad wird aus dem aktuellen Skriptordner berechnet. Für die erneute Verbindung ist Disconnect erforderlich. Fehler können mit Try/Catch abgefangen werden.
- `Disconnect() → null`: stoppt den lokalen Empfang, löscht Token und Cursor; Das Objekt kann wieder verbunden werden. `Dispose() → null`: Schließt das Objekt vollständig.
- `SendMessage(text, recipient) → string`: ID Nachricht empfangen. Parameter - Text- und String-Chat ID Telegram, Kanal ID Discord oder ID Viber-Abonnent. Längenbegrenzungen: jeweils 4096/2000/7000; auch Viber JSON ≤30000 Bytes. Leertext ist verboten. Discord erstellt keine Erwähnungen aller Personen/Rollen.
- `WatchChannel(channelId) → null`: Discord, merkt sich die aktuell letzte Nachricht und liest nur die nachfolgenden. `WatchChannel(channelId, afterMessageId) → null`: beginnt nach der angegebenen Zeichenfolge ID; „0“ beinhaltet den Verlauf. Bis zu 32 Kanäle pro Objekt.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 Zeitüberschreitung. Bereich 0..20 Sekunden; Ein leeres Array bedeutet, dass keine Textnachrichten verfügbar sind. Telegram verwendet long-Polling, Discord fragt ausgewählte Kanäle ab, Viber liest die Webhook-Warteschlange. Die Netzwerkanfrage kann bis zu 30 Sekunden dauern.
- Jeweils MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. Ein Telegram-Beitrag von einem Kanal darf nicht SenderId haben. Anhänge, Nicht-Text-Ereignisse und Discord-Nachrichten von Bots werden nicht zurückgegeben.
- `RetryAfter() → int`: wie viele Sekunden nach der Einschränkung des Dienstes gewartet werden soll. Vor Ablauf dieser Frist werden neue HTTP-Anfragen nicht ausgeführt. Das Senden nach einem Fehler wird nicht automatisch wiederholt: Möglicherweise hat der Server die Nachricht bereits empfangen.
- `StartReceiver(localPort, publicHttpsUrl) → int`: Nur Viber; Port 1..65535, gibt den belegten lokalen Port zurück. Die öffentliche HTTPS-Adresse muss mit /viber/ enden und POST an 127.0.0.1:port/viber/ mit dem Originaltext und dem Signaturheader im Voraus weiterleiten. Die Methode registriert einen Webhook bei Viber.
- Sie benötigen ein Bot-Token, kein persönliches Kontopasswort. Telegramm mit einem vorhandenen Webhook wird abgelehnt, ohne ihn zu entfernen. Discord erfordert Lese-/Sendeberechtigungen für den Kanal und MESSAGE_CONTENT für barrierefreien Text; Viber sendet an abonnierte Benutzer.
- Empfangen speichert den Cursor erst, nachdem der gesamte Stapel analysiert wurde. Telegram/Discord gibt bis zu 100 Einträge pro Anfrage zurück; Rufen Sie „Receive“ für nachfolgende Pakete erneut auf. Discord ohne das zweite Argument WatchChannel überspringt die alte Geschichte.
- Viber prüft den HMAC-SHA256 des Quellkörpers. Warteschlange – 100-Nachrichten, wiederholt ID werden für die letzten 2048-Zustellungen gespeichert; Überlauf ergibt HTTP 503 für einen erneuten Versuch durch den Dienst. Sie benötigen einen HTTPS-Proxy mit Content-Length; Chunked-Anfragen bei lokaler Eingabe werden abgelehnt.
- Das Token wird nicht im Connect-Profil, im Fehlertext oder im Argumentverlauf aufgezeichnet. Verwenden Sie ConnectFromFile, um zu vermeiden, dass es in Skriptvariablen gespeichert wird, die für den Debugger sichtbar sind. Veröffentlichen Sie keine Tokendateien.
- Erstellen Sie ein Objekt innerhalb einer Prozedur. Nicht mehr als 32 gleichzeitig; Mit/Entsorgen wird es früher freigegeben. Wenn ein Skript abgeschlossen wird, fehlschlägt oder stoppt, werden alle seine Messenger-Objekte geschlossen. Durch das Schließen des Viber-Receivers wird der Webhook nicht aus dem Dienst gelöscht.
- Dies ist eine Textschnittstelle: Sie führt den empfangenen Text nicht als Code aus und verbindet keine Spielkonten. Die Bedingungen für das Vertrauen des Absenders werden vom Skript selbst festgelegt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Telegramm: Benachrichtigung nach Abschluss der Arbeiten – Direktskript

**Parameter und Ablauf:**

- Platzieren Sie telegram-token.txt neben dem Skript und ersetzen Sie 12345678 durch Ihren Chat ID. Das Beispiel sendet eine Benachrichtigung und gibt die Zeichenfolge ID zurück; Der Empfang einer Serverantwort bestätigt nicht das menschliche Lesen.
- Sie benötigen Ihre eigenen Bot-Einstellungen. Beispiele werden mit lokalen Testantworten getestet; Sie wurden nicht an echte Benutzer gesendet.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2. Discord: Anforderung des ausgewählten Benutzers stoppen – Skriptfunktion

**Parameter und Ablauf:**

- Geben Sie Ihren Kanal und den zulässigen Absender ID ein. true bedeutet, dass dieser Scheck den Textstopp von ihm erhalten hat; Das Beispiel selbst stoppt die Bewegung nicht. Dieses Ergebnis kann in Ihrer eigenen Arbeitszyklusbedingung verwendet werden.
- Sie benötigen Ihre eigenen Bot-Einstellungen. Beispiele werden mit lokalen Testantworten getestet; Sie wurden nicht an echte Benutzer gesendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 3. Empfängereinstellungen aus der JSON-Datei laden – Skriptklasse

**Parameter und Ablauf:**

- System.Text.Json liest den lokalen Port/publicUrl. Das Token wird in einer separaten lokalen Datei gespeichert; Tatsächliche Versendungen werden in diesem Beispiel nicht durchgeführt. Es wird auf vertrauenswürdiges SenderId geprüft, nicht auf beliebigen eingehenden Text.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
