[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Gibt einen Server aus der Liste der Shards und ein Zeichen für die spätere Anmeldung an. Nützlich, wenn das Skript von einem bestimmten Charakter desselben Kontos erneut verbunden werden muss.

## Parameter

- `ShardName` – Optionaler Anzeigename des Servers aus der Anmeldeliste, nicht IP oder Port. Ein leerer oder fehlender Wert wird vom aktuellen ShardName übernommen. Leerzeichen an den Rändern werden entfernt.
- `CharName` – Optionaler Name eines vorhandenen Kontocharakters. Ein leerer oder fehlender Wert erhält, sofern bekannt, den Namen self. Dies ist der Name, nicht die Steckplatznummer oder serial; Ein nicht leerer Name hat Vorrang vor einem Profilslot.
- `UseAtEveryConnect` – Optionales Flag: false/0 standardmäßig – einmalige Auswahl; true/1 oder eine andere Ganzzahl ungleich Null – Speichern Sie die Auswahl für zukünftige Anmeldungen in dieser Sitzung.

## Rückgabewert

void – kein Wert. Dadurch wird die nächste Eingabe eingerichtet und nicht die Verbindung oder Existenz des Charakters bestätigt.

## Verhalten

- Im Manager werden Nonces über fehlgeschlagene Netzwerkversuche hinweg gespeichert und erst nach dem Eintritt in die Welt verbraucht. Bei der nächsten Verbindung kehren Sie zu den Profileinstellungen zurück. Eine dauerhafte Auswahl bleibt bestehen, bis eine neue Einstellung oder der Sitzungseigentümer endet. Die Managerprofildatei wird nicht überschrieben. Die neue Einstellung während der Anmeldung gilt für die nächste Anmeldung und geht nicht verloren, wenn die aktuelle abgeschlossen ist.
- In einem separaten grafischen Client wird der Server als LastServerName gespeichert, das Zeichen wird als LastCharacterManager gespeichert. Nach erfolgreicher Anmeldung ist der Charakter auch der zuletzt verwendete: Wegwerfbarkeit bedeutet nicht, dass automatisch zum vorherigen Charakter zurückgekehrt wird. Die permanente Überschreibung bleibt im aktuellen Prozess bestehen.
- Der Befehl selbst aktiviert keine automatische Wiederverbindung und unterbricht die Verbindung nicht. Hierzu werden SetARStatus, Connect und Disconnect separat verwendet. Namen müssen in den Serverlisten vorhanden sein; Beim Vergleich wird die Groß-/Kleinschreibung nicht beachtet. Wenn die automatische Zeicheneingabe im Manager deaktiviert ist, bleibt die manuelle Auswahl bestehen. Der Name self ist möglicherweise offline nicht bekannt: Geben Sie Namen explizit an. Der Befehl ändert nichts an Konto, Passwort, IP, Port und Verschlüsselung; Leere Werte ohne verfügbaren aktuellen Namen löschen die zuvor festgelegte Auswahl nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. SetARExtParams – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel funktioniert nur online. Die beiden leeren Zeilen übernehmen die aktuellen Namen; true speichert sie für wiederholte Anmeldungen, SetARStatus(true) aktiviert die Richtlinie zur automatischen Wiederverbindung. Es erfolgt keine sofortige Wiederverbindung.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Im zweiten Beispiel wird „Example Character“ nur ausgewählt, wenn dieser Name im echten GetCharsListForShard steht. Das Array ist mit 0 indiziert; ToLowerInvariant vergleicht Namen ohne Berücksichtigung der Groß- und Kleinschreibung. false bedeutet eine erfolgreiche Eingabe, nach der Konfiguration wird die automatische Wiederverbindung aktiviert und Disconnect wird aufgerufen. Ersetzen Sie den Namen durch Ihren. Wenn kein Name vorhanden ist, bleibt die Verbindung erhalten. Die automatische Pause kann die Rückkehr verzögern, bis die Verbindung wiederhergestellt ist.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Das dritte Beispiel wird von einem laufenden Offline-Skript aus gestartet. Beispiel-Shard und Beispiel-Zeichen werden explizit angegeben; Ersetzen Sie sie durch echte Namen. true behält die Auswahl bei, false in SetARStatus deaktiviert automatische Wiederholungsversuche, Connect fordert eine Eingabe an. Sie benötigen Ihre gespeicherten Kontodaten. Connect wartet nicht darauf, dass die Welt bereit ist; Ein automatisch angehaltenes Skript erreicht diese Zeilen nicht, ohne fortzufahren.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
