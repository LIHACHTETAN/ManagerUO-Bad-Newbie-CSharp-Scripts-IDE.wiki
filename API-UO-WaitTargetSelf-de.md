# UO.WaitTargetSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bereitet eine Antwort an das nächste Serverziel über den Alias self vor.

## Genaue Syntax

```text
UO.WaitTargetSelf() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; Lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitTargetSelf

Bereitet eine Antwort an das nächste Serverziel über den Alias self vor.

Eingetragene Formulare:
```text
UO.WaitTargetSelf() -> Unit
```

Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.

Getestetes Fragment C#:
```csharp
public void WaitTargetSelf() => WaitTargetObject("self");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetSelf`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Bereiten Sie das Ziel vor

```vb
# Bereiten Sie das Ziel vor
#
# Bereitet eine Antwort an das nächste Serverziel über den Alias self vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # Es gibt keine Argumente; self wird verwendet.
    # Der Befehl öffnet nicht das Visier und führt die Aktion selbst aus.

    UO.WaitTargetSelf()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; self wird verwendet.
- Der Befehl öffnet nicht das Visier und führt die Aktion selbst aus.

### Überprüfen Sie die Anwesenheit des ausgewählten Objekts

```vb
# Überprüfen Sie die Anwesenheit des ausgewählten Objekts
#
# Bereitet eine Antwort an das nächste Serverziel über den Alias self vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # Für diese Fertigkeit muss self zum geladenen Charakter aufgelöst werden.
    # Die Exists-Prüfung eliminiert das unbekannte Objekt; Auswahl des Objekttyps und der Fähigkeitsgültigkeit
    # bleiben Skriptbedingungen.

    IF UO.Exists('self') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetSelf()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Für diese Fertigkeit muss self zum geladenen Charakter aufgelöst werden.
- Die Exists-Prüfung eliminiert das unbekannte Objekt; Die Wahl des Objekttyps und die Gültigkeit der Fähigkeit bleiben Skriptbedingungen.

### Ein vorbereitetes Ziel abbrechen

```vb
# Ein vorbereitetes Ziel abbrechen
#
# Bereitet eine Antwort an das nächste Serverziel über den Alias self vor.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; nicht als true/false verwenden,
# serial oder type. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

SUB Main()
    # IsWaitTargetActive überprüft die Antwortwarteschlange.
    # CancelWaitTarget entfernt die Vorbereitung, ohne den bereits geöffneten benutzerdefinierten Bereich zu schließen.

    UO.WaitTargetSelf()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsWaitTargetActive überprüft die Antwortwarteschlange.
- CancelWaitTarget entfernt die Vorbereitung, ohne den bereits geöffneten benutzerdefinierten Bereich zu schließen.

---

[ru](API-UO-WaitTargetSelf) · [en](API-UO-WaitTargetSelf-en) · [uk](API-UO-WaitTargetSelf-uk) · [de](API-UO-WaitTargetSelf-de) · [fr](API-UO-WaitTargetSelf-fr) · [it](API-UO-WaitTargetSelf-it) · [es](API-UO-WaitTargetSelf-es) · [zh-tw](API-UO-WaitTargetSelf-zh-tw) · [ja](API-UO-WaitTargetSelf-ja) · [ko](API-UO-WaitTargetSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
