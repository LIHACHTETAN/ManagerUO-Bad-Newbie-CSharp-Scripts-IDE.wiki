# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.

## Genaue Syntax

```text
UO.SetRec() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias löscht state.RecordedAction und setzt recordNextLegacyAction=true. Der nächste Aufruf desselben legacy-dispatcher, außer SetRec/UseRec, serialisiert den Namen und die Argumente vor der Ausführung des Befehls und löscht dann das Flag.
- Dabei werden nicht alle Mausaktionen, alle UO getters oder Serverereignisse aufgezeichnet. Wiederholt nur einen Befehl eines unterstützten legacy-dispatcher. Der alte Speicher wird sofort gelöscht.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.
- Die Aufzeichnung erhält Integer, Decimal, String, rekursive Array und Unit. Andere Object werden als ToString-Text gespeichert; ihre Objekt-/Handle-Identität wird beim Wiederholen nicht wiederhergestellt.
- RecordedAction ist gemeinsamer Profilzustand, recordNextLegacyAction/replayingLegacyAction sind jedoch privat für diese InjectionApiUO-Instanz. Nur sie zeichnet ihren nächsten Legacy-Aufruf auf. Ein anderes Skript kann die gespeicherte gemeinsame Aufzeichnung löschen/wiederholen, ohne ihr Bereitschaftsflag zu verbrauchen.
- Nur SetRec() ohne Argumente ist registriert. Es löscht RecordedAction sofort; remain() liefert 0, bis diese Instanz eine folgende Legacy-Aktion aufzeichnet. Bereitschaft allein erzeugt keine gespeicherte Aktion. remain() liest, ohne das Bereitschaftsflag zu verbrauchen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.

ExecuteLegacyManualAlias löscht state.RecordedAction und setzt recordNextLegacyAction=true. Der nächste Aufruf desselben legacy-dispatcher, außer SetRec/UseRec, serialisiert den Namen und die Argumente vor der Ausführung des Befehls und löscht dann das Flag.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias löscht state.RecordedAction und setzt recordNextLegacyAction=true. Der nächste Aufruf desselben legacy-dispatcher, außer SetRec/UseRec, serialisiert den Namen und die Argumente vor der Ausführung des Befehls und löscht dann das Flag.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

Die Aufzeichnung erhält Integer, Decimal, String, rekursive Array und Unit. Andere Object werden als ToString-Text gespeichert; ihre Objekt-/Handle-Identität wird beim Wiederholen nicht wiederhergestellt.

Die Aufzeichnung erhält Integer, Decimal, String, rekursive Array und Unit. Andere Object werden als ToString-Text gespeichert; ihre Objekt-/Handle-Identität wird beim Wiederholen nicht wiederhergestellt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SerializeRecordedValue`.

#### 4. RecordedActionRemain

Nur SetRec() ohne Argumente ist registriert. Es löscht RecordedAction sofort; remain() liefert 0, bis diese Instanz eine folgende Legacy-Aktion aufzeichnet. Bereitschaft allein erzeugt keine gespeicherte Aktion. remain() liest, ohne das Bereitschaftsflag zu verbrauchen.

Nur SetRec() ohne Argumente ist registriert. Es löscht RecordedAction sofort; remain() liefert 0, bis diese Instanz eine folgende Legacy-Aktion aufzeichnet. Bereitschaft allein erzeugt keine gespeicherte Aktion. remain() liest, ohne das Bereitschaftsflag zu verbrauchen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RecordedActionRemain`.

Dabei werden nicht alle Mausaktionen, alle UO getters oder Serverereignisse aufgezeichnet. Wiederholt nur einen Befehl eines unterstützten legacy-dispatcher. Der alte Speicher wird sofort gelöscht.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.

    # Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.
    UO.SetRec()
    UO.Light(15)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.

### Explizite Option

```vb
# Explizite Option
#
# Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias löscht state.RecordedAction und setzt recordNextLegacyAction=true.
    # Beim nächsten Aufruf desselben legacy-dispatcher, außer SetRec/UseRec, werden der Name und die Argumente serialisiert
    # führt den Befehl aus und löscht dann das Flag.

    # ExecuteLegacyManualAlias löscht state.RecordedAction und setzt recordNextLegacyAction=true. Der nächste Aufruf desselben legacy-dispatcher, außer SetRec/UseRec, serialisiert den Namen und die Argumente vor der Ausführung des Befehls und löscht dann das Flag.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias löscht state.RecordedAction und setzt recordNextLegacyAction=true. Der nächste Aufruf desselben legacy-dispatcher, außer SetRec/UseRec, serialisiert den Namen und die Argumente vor der Ausführung des Befehls und löscht dann das Flag.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Bereitet die Aufzeichnung des nächsten legacy-Befehls UO vor.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Dabei werden nicht alle Mausaktionen, alle UO getters oder Serverereignisse aufgezeichnet. Nur Wiederholungen
    # ein Befehl, der von legacy-dispatcher unterstützt wird. Der alte Speicher wird sofort gelöscht.

    # Dabei werden nicht alle Mausaktionen, alle UO getters oder Serverereignisse aufgezeichnet. Wiederholt nur einen Befehl eines unterstützten legacy-dispatcher. Der alte Speicher wird sofort gelöscht.
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dabei werden nicht alle Mausaktionen, alle UO getters oder Serverereignisse aufgezeichnet. Wiederholt nur einen Befehl eines unterstützten legacy-dispatcher. Der alte Speicher wird sofort gelöscht.

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
