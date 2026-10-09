# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wiederholt den gespeicherten legacy-Befehl UO.

## Genaue Syntax

```text
UO.UseRec() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- TryDeserializeRecordedLegacyAction prüft das Präfix YOKOREC1 und die Argumente typed. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den gespeicherten Argumenten auf.
- Das Flag replayingLegacyAction schützt die Wiedergabe vor dem Schreiben selbst und wird von finally auch im Fehlerfall gelöscht. Der Eintrag wird nach der Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden entsprechend der gespeicherten Typen und der aktuellen Welt aufgelöst.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.
- Die Aufzeichnung erhält Integer, Decimal, String, rekursive Array und Unit. Andere Object werden als ToString-Text gespeichert; ihre Objekt-/Handle-Identität wird beim Wiederholen nicht wiederhergestellt.
- RecordedAction ist gemeinsamer Profilzustand, recordNextLegacyAction/replayingLegacyAction sind jedoch privat für diese InjectionApiUO-Instanz. Nur sie zeichnet ihren nächsten Legacy-Aufruf auf. Ein anderes Skript kann die gespeicherte gemeinsame Aufzeichnung löschen/wiederholen, ohne ihr Bereitschaftsflag zu verbrauchen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Wiederholt den gespeicherten legacy-Befehl UO.

TryDeserializeRecordedLegacyAction prüft das Präfix YOKOREC1 und die Argumente typed. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den gespeicherten Argumenten auf.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction prüft das Präfix YOKOREC1 und die Argumente typed. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den gespeicherten Argumenten auf.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

Die Aufzeichnung erhält Integer, Decimal, String, rekursive Array und Unit. Andere Object werden als ToString-Text gespeichert; ihre Objekt-/Handle-Identität wird beim Wiederholen nicht wiederhergestellt.

Die Aufzeichnung erhält Integer, Decimal, String, rekursive Array und Unit. Andere Object werden als ToString-Text gespeichert; ihre Objekt-/Handle-Identität wird beim Wiederholen nicht wiederhergestellt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SerializeRecordedValue`.

Das Flag replayingLegacyAction schützt die Wiedergabe vor dem Schreiben selbst und wird von finally auch im Fehlerfall gelöscht. Der Eintrag wird nach der Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden entsprechend der gespeicherten Typen und der aktuellen Welt aufgelöst.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Wiederholt den gespeicherten legacy-Befehl UO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Wiederholt den gespeicherten legacy-Befehl UO.

    # Wiederholt den gespeicherten legacy-Befehl UO.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Wiederholt den gespeicherten legacy-Befehl UO.

### Explizite Option

```vb
# Explizite Option
#
# Wiederholt den gespeicherten legacy-Befehl UO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # TryDeserializeRecordedLegacyAction prüft das Präfix YOKOREC1 und die Argumente typed. Nein/falsch
    # Eintrag – lokale Nachricht, keine Aktion. Ein gültiger Eintrag ruft auf
    # ExecuteLegacyManualAlias mit gespeichertem Namen und Argumenten.

    # TryDeserializeRecordedLegacyAction prüft das Präfix YOKOREC1 und die Argumente typed. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den gespeicherten Argumenten auf.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- TryDeserializeRecordedLegacyAction prüft das Präfix YOKOREC1 und die Argumente typed. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den gespeicherten Argumenten auf.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Wiederholt den gespeicherten legacy-Befehl UO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Das Flag replayingLegacyAction schützt die Wiedergabe vor dem Schreiben selbst und wird sogar von finally gelöscht
    # im Fehlerfall. Der Eintrag wird nach Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial
    # werden entsprechend den gespeicherten Typen und der aktuellen Welt aufgelöst.

    # Das Flag replayingLegacyAction schützt die Wiedergabe vor dem Schreiben selbst und wird von finally auch im Fehlerfall gelöscht. Der Eintrag wird nach der Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden entsprechend der gespeicherten Typen und der aktuellen Welt aufgelöst.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Das Flag replayingLegacyAction schützt die Wiedergabe vor dem Schreiben selbst und wird von finally auch im Fehlerfall gelöscht. Der Eintrag wird nach der Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden entsprechend der gespeicherten Typen und der aktuellen Welt aufgelöst.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
