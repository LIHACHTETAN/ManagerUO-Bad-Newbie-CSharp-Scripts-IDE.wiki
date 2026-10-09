# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wählt einen Server aus der Shardliste und einen Charakter für eine spätere Anmeldung mit demselben Konto.

## Genaue Syntax

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## Parameter

- `ShardName` — Optionaler Anzeigename aus der Serverliste, keine IP und kein Port. Leer oder ausgelassen verwendet den aktuellen ShardName; äußere Leerzeichen werden entfernt.
- `CharName` — Optionaler vorhandener Charaktername. Leer oder ausgelassen verwendet, soweit bekannt, den Namen von self. Kein Slot und keine Serial; ein Name hat Vorrang vor dem Profilslot.
- `UseAtEveryConnect` — Optional: FALSE/0 standardmäßig für eine erfolgreiche Anmeldung; TRUE/1 oder eine andere ganze Zahl ungleich null behält die Auswahl für weitere Anmeldungen dieser Sitzung.

## Rückgabewert

Unit: kein Wert. Konfiguriert die nächste Anmeldung, bestätigt weder Verbindung noch Existenz des Charakters.

## Verhalten

- Im Manager übersteht eine einmalige Auswahl fehlgeschlagene Netzwerkversuche und wird erst beim Welteintritt verbraucht. Danach gelten die Profileinstellungen. Eine dauerhafte Auswahl gilt bis zur Änderung oder zum Ende des Sitzungseigners; die Profildatei bleibt unverändert. Eine während der Anmeldung neu gesetzte Auswahl bleibt für die nächste Anmeldung erhalten.
- Im eigenständigen grafischen Client wird der Server als LastServerName gespeichert; LastCharacterManager verwaltet den Charakter. Erfolgreiche Anmeldung merkt sich auch den zuletzt verwendeten Charakter: einmalig bedeutet keine automatische Rückkehr zum vorherigen. Ein dauerhafter Override gilt im laufenden Prozess.
- Aktiviert weder automatische Wiederverbindung noch Trennung. SetARStatus, Connect und Disconnect sind getrennte Aufrufe. Namen müssen in den Serverlisten vorkommen; Groß-/Kleinschreibung ist egal. Ohne automatische Charakteranmeldung im Manager bleibt die manuelle Auswahl erforderlich. Offline self kann unbekannt sein: Namen explizit angeben. Konto, Passwort, IP, Port und Encryption bleiben gleich; leere Werte ohne bekannten aktuellen Namen löschen keine frühere Auswahl.

### Interne Funktionen: vom Aufruf zum Ergebnis

Wählt einen Server aus der Shardliste und einen Charakter für eine spätere Anmeldung mit demselben Konto.

#### 1. ExecuteClientApiCompatibility

Optionaler Anzeigename aus der Serverliste, keine IP und kein Port. Leer oder ausgelassen verwendet den aktuellen ShardName; äußere Leerzeichen werden entfernt. Optionaler vorhandener Charaktername. Leer oder ausgelassen verwendet, soweit bekannt, den Namen von self. Kein Slot und keine Serial; ein Name hat Vorrang vor dem Profilslot. Optional: FALSE/0 standardmäßig für eine erfolgreiche Anmeldung; TRUE/1 oder eine andere ganze Zahl ungleich null behält die Auswahl für weitere Anmeldungen dieser Sitzung.

Unit: kein Wert. Konfiguriert die nächste Anmeldung, bestätigt weder Verbindung noch Existenz des Charakters.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

Im Manager übersteht eine einmalige Auswahl fehlgeschlagene Netzwerkversuche und wird erst beim Welteintritt verbraucht. Danach gelten die Profileinstellungen. Eine dauerhafte Auswahl gilt bis zur Änderung oder zum Ende des Sitzungseigners; die Profildatei bleibt unverändert. Eine während der Anmeldung neu gesetzte Auswahl bleibt für die nächste Anmeldung erhalten. Im eigenständigen grafischen Client wird der Server als LastServerName gespeichert; LastCharacterManager verwaltet den Charakter. Erfolgreiche Anmeldung merkt sich auch den zuletzt verwendeten Charakter: einmalig bedeutet keine automatische Rückkehr zum vorherigen. Ein dauerhafter Override gilt im laufenden Prozess.

Aktiviert weder automatische Wiederverbindung noch Trennung. SetARStatus, Connect und Disconnect sind getrennte Aufrufe. Namen müssen in den Serverlisten vorkommen; Groß-/Kleinschreibung ist egal. Ohne automatische Charakteranmeldung im Manager bleibt die manuelle Auswahl erforderlich. Offline self kann unbekannt sein: Namen explizit angeben. Konto, Passwort, IP, Port und Encryption bleiben gleich; leere Werte ohne bekannten aktuellen Namen löschen keine frühere Auswahl.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetReconnectSelection`.

#### 3. BeginAttempt

Im Manager übersteht eine einmalige Auswahl fehlgeschlagene Netzwerkversuche und wird erst beim Welteintritt verbraucht. Danach gelten die Profileinstellungen. Eine dauerhafte Auswahl gilt bis zur Änderung oder zum Ende des Sitzungseigners; die Profildatei bleibt unverändert. Eine während der Anmeldung neu gesetzte Auswahl bleibt für die nächste Anmeldung erhalten.

Optionaler vorhandener Charaktername. Leer oder ausgelassen verwendet, soweit bekannt, den Namen von self. Kein Slot und keine Serial; ein Name hat Vorrang vor dem Profilslot.

Projektquelle: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; Funktion `BeginAttempt`.

#### 4. CompleteLogin

Im Manager übersteht eine einmalige Auswahl fehlgeschlagene Netzwerkversuche und wird erst beim Welteintritt verbraucht. Danach gelten die Profileinstellungen. Eine dauerhafte Auswahl gilt bis zur Änderung oder zum Ende des Sitzungseigners; die Profildatei bleibt unverändert. Eine während der Anmeldung neu gesetzte Auswahl bleibt für die nächste Anmeldung erhalten.

Unit: kein Wert. Konfiguriert die nächste Anmeldung, bestätigt weder Verbindung noch Existenz des Charakters.

Projektquelle: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; Funktion `CompleteLogin`.

Aktiviert weder automatische Wiederverbindung noch Trennung. SetARStatus, Connect und Disconnect sind getrennte Aufrufe. Namen müssen in den Serverlisten vorkommen; Groß-/Kleinschreibung ist egal. Ohne automatische Charakteranmeldung im Manager bleibt die manuelle Auswahl erforderlich. Offline self kann unbekannt sein: Namen explizit angeben. Konto, Passwort, IP, Port und Encryption bleiben gleich; leere Werte ohne bekannten aktuellen Namen löschen keine frühere Auswahl.


## Beispiele

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# Wählt einen Server aus der Shardliste und einen Charakter für eine spätere Anmeldung mit
# demselben Konto.
#
# Unit: kein Wert. Konfiguriert die nächste Anmeldung, bestätigt weder Verbindung noch Existenz
# des Charakters.

SUB Main()
    # Beispiel 1 erfordert online. Leere Zeichenfolgen wählen aktuelle Namen; TRUE behält sie und
    # SetARStatus(TRUE) aktiviert Wiederverbindung ohne sofortige Neuanmeldung.

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 1 erfordert online. Leere Zeichenfolgen wählen aktuelle Namen; TRUE behält sie und SetARStatus(TRUE) aktiviert Wiederverbindung ohne sofortige Neuanmeldung.

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# Wählt einen Server aus der Shardliste und einen Charakter für eine spätere Anmeldung mit
# demselben Konto.
#
# Unit: kein Wert. Konfiguriert die nächste Anmeldung, bestätigt weder Verbindung noch Existenz
# des Charakters.

SUB Main()
    # Beispiel 2 sucht Example Character in GetCharsListForShard. Indizes beginnen bei 0; LCase
    # ignoriert die Schreibweise. FALSE gilt für eine erfolgreiche Anmeldung, danach werden
    # Wiederverbindung und Disconnect ausgelöst. Namen ersetzen. Fehlt er, bleibt die Verbindung
    # bestehen. Automatische Pause kann RETURN bis zur Wiederanmeldung verzögern.

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 2 sucht Example Character in GetCharsListForShard. Indizes beginnen bei 0; LCase ignoriert die Schreibweise. FALSE gilt für eine erfolgreiche Anmeldung, danach werden Wiederverbindung und Disconnect ausgelöst. Namen ersetzen. Fehlt er, bleibt die Verbindung bestehen. Automatische Pause kann RETURN bis zur Wiederanmeldung verzögern.

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# Wählt einen Server aus der Shardliste und einen Charakter für eine spätere Anmeldung mit
# demselben Konto.
#
# Unit: kein Wert. Konfiguriert die nächste Anmeldung, bestätigt weder Verbindung noch Existenz
# des Charakters.

SUB Main()
    # Beispiel 3 läuft in einem aktiven Offline-Skript. Example Shard und Example Character
    # ersetzen. TRUE behält die Auswahl, SetARStatus(FALSE) deaktiviert Wiederholungen, Connect
    # fordert einmalige Anmeldung mit gespeicherten Zugangsdaten an, ohne auf die Welt zu warten.
    # Ein automatisch pausiertes Skript muss zuvor fortgesetzt werden.

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 3 läuft in einem aktiven Offline-Skript. Example Shard und Example Character ersetzen. TRUE behält die Auswahl, SetARStatus(FALSE) deaktiviert Wiederholungen, Connect fordert einmalige Anmeldung mit gespeicherten Zugangsdaten an, ohne auf die Welt zu warten. Ein automatisch pausiertes Skript muss zuvor fortgesetzt werden.

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
