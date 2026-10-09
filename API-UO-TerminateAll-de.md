# UO.TerminateAll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert einen Notstopp aller aktiven Basic-Skripte für diesen Client an: einzelne Prozeduren, reguläre Skripte, Autoload und integrierte Beispiele. Bricht ausstehende Prozeduren ab, einschließlich solcher, die darauf warten, eine Datei vorzubereiten und den Debugger neu zu starten, sodass sie nach dem Stoppen nicht ausgeführt werden.

## Genaue Syntax

```text
UO.TerminateAll() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit: kein Ergebnis. Der Befehl fordert den Abbruch aller aktuellen Ausführungen an und gibt die Kontrolle an den aufrufenden Code zurück, wenn er nicht selbst abgebrochen wurde. Arbeitsthreads werden bereinigt, nachdem ihre Abbruchprüfungen ausgelöst wurden.

## Verhalten

- Die genaue Syntax ist UO.TerminateAll(), ohne Leerzeichen im Namen und ohne Argumente. UO.Terminate("all") wird als kompatibler alternativer Eintrag unterstützt.
- Stoppt laufende Prozeduren, manuell angehaltene und mit Haltepunkten versehene Prozeduren, integrierte Wartezeiten und registrierte verzögerte Ausführungen. Es ist sicher, zurückzurufen, wenn es keine Arbeit gibt.
- Das Entfernen lokaler Sehenswürdigkeiten und automatischer Routen berücksichtigt deren Besitzer. Die verbleibende Route des gestoppten Skripts wird im Spielthread abgebrochen. Die neue Route des Benutzers, die sie ersetzt hat, wird gespeichert. Bereits versendete Antragspakete werden nicht storniert.
- Wenn Sie einen Befehl von einem laufenden SUB aus aufrufen, wird auch dieser SUB abgebrochen: Die Zeilen nach TerminateAll() sollten nicht ausgeführt werden. Der freigegebene Client und seine Netzwerkverbindung funktionieren weiterhin.
- Das Kontrollkästchen für einen gleichzeitigen Start blockiert den Befehl nicht. Um zu verhindern, dass der Notrufschlüssel vom Start eines anderen SUB abhängt, verwenden Sie die Makroaktion Basic Command mit dem Text UO.TerminateAll().
- Der Befehl gilt für die Basic-Skripte dieses Clients. Die einzelnen AutoLoot/AutoBuy/AutoSell-Dienste in Bad Newbie werden dadurch nicht deaktiviert und es hat keine Auswirkungen auf andere laufende Clients.
- Durch „Abbrechen“ werden Aktionen, die bereits an den Server gesendet wurden, nicht rückgängig gemacht. Nativer Plugin-Code von Drittanbietern ohne Stornierungsunterstützung kann nicht sicher zusammen mit dem Stream zerstört werden. Neue explizite Starts nach der Befehlsausführung sind zulässig; Wenn das Kontrollkästchen aktiviert ist, warten sie darauf, dass Speicherplatz frei wird, d. h. der Versuch wird übersprungen und nicht in die Warteschlange gestellt, bis die Bereinigung abgeschlossen ist.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TerminateAll

Fordert einen Notstopp aller aktiven Basic-Skripte für diesen Client an: einzelne Prozeduren, reguläre Skripte, Autoload und integrierte Beispiele. Bricht ausstehende Prozeduren ab, einschließlich solcher, die darauf warten, eine Datei vorzubereiten und den Debugger neu zu starten, sodass sie nach dem Stoppen nicht ausgeführt werden.

Eingetragene Formulare:
```text
UO.TerminateAll() -> Unit
```

Die genaue Syntax ist UO.TerminateAll(), ohne Leerzeichen im Namen und ohne Argumente. UO.Terminate("all") wird als kompatibler alternativer Eintrag unterstützt.

Getestetes Fragment C#:
```csharp
public void TerminateAll() => bridge.Terminate("all");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TerminateAll`.

#### 2. Terminate

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Stoppt laufende Prozeduren, manuell angehaltene und mit Haltepunkten versehene Prozeduren, integrierte Wartezeiten und registrierte verzögerte Ausführungen. Es ist sicher, zurückzurufen, wenn es keine Arbeit gibt.

Getestetes Fragment C#:
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Terminate`.

Unit: kein Ergebnis. Der Befehl fordert den Abbruch aller aktuellen Ausführungen an und gibt die Kontrolle an den aufrufenden Code zurück, wenn er nicht selbst abgebrochen wurde. Arbeitsthreads werden bereinigt, nachdem ihre Abbruchprüfungen ausgelöst wurden.


## Beispiele

### Weisen Sie einen allgemeinen Notrufschlüssel zu

```text
UO.TerminateAll()
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter. Fügen Sie die Zeile mit der Aktion Basic Command in das Makro ein, weisen Sie eine praktische Tastenkombination zu und speichern Sie.
- Wenn Sie darauf klicken, wird der Abbruch direkt an alle Skripte gesendet. Es wird kein zusätzlicher SUB erstellt, sodass das Deaktivieren gleichzeitiger Prozeduren das Stoppen nicht beeinträchtigt.
- Der gleiche Befehl ist im Chat verfügbar: ,terminateall mit dem Standard-Präfix Komma.

### Verhindern Sie, dass alle Skripte innerhalb eines funktionierenden Skripts nachsehen

```vb
# Verhindern Sie, dass alle Skripte innerhalb eines funktionierenden Skripts nachsehen
#
# Fordert einen Notstopp aller aktiven Basic-Skripte dieses Clients an: Einzelperson
# Prozeduren, reguläre Skripte, Autoload und integrierte Beispiele. Bricht ausstehende Starts ab
# Routinen, einschließlich derjenigen, die darauf warten, die Datei vorzubereiten und den Debugger neu zu starten, damit sie dies nicht tun
# begann nach dem Anhalten.
#
# Unit: kein Ergebnis. Der Befehl fordert den Abbruch aller aktuellen Läufe an und gibt die Kontrolle zurück
# an den aufrufenden Code, es sei denn, er selbst wurde storniert. Arbeitsthreads werden anschließend bereinigt
# Auslösen ihrer Stornierungsprüfungen.

SUB Main()
    # TerminateAll hat keine Parameter. Bedingung UO.Dead() prüft den Tod des Charakters vor dem nächsten
    # Iteration.
    # Wenn die Bedingung erfüllt ist, werden sowohl der aktuelle Main als auch die verbleibenden Läufe von Basic abgebrochen. Nachricht Print
    # befindet sich vor dem Stopp, da danach der Code für diese Prozedur stoppt.
    # WAIT(250) gibt in diesem Beispiel die Pause 250 Millisekunden zwischen den Prüfungen an. Der Stoppbefehl ist nicht vorhanden
    # Ändert die Dauer normaler Skriptpausen.

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # Hier wird eine sichere Iteration Ihrer Arbeit durchgeführt.
        WAIT(250)
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- TerminateAll hat keine Parameter. Die Bedingung UO.Dead() prüft, ob der Charakter vor der nächsten Iteration gestorben ist.
- Wenn die Bedingung erfüllt ist, werden sowohl der aktuelle Main als auch die verbleibenden Läufe von Basic abgebrochen. Die Meldung Print steht vor dem Stopp, da danach der Code für diese Prozedur stoppt.
- WAIT(250) gibt in diesem Beispiel die Pause 250 Millisekunden zwischen den Prüfungen an. Der Stoppbefehl ändert nicht die Länge normaler Skriptpausen.

### Kompatible Form mit all

```vb
# Kompatible Form mit all
#
# Fordert einen Notstopp aller aktiven Basic-Skripte dieses Clients an: Einzelperson
# Prozeduren, reguläre Skripte, Autoload und integrierte Beispiele. Bricht ausstehende Starts ab
# Routinen, einschließlich derjenigen, die darauf warten, die Datei vorzubereiten und den Debugger neu zu starten, damit sie dies nicht tun
# begann nach dem Anhalten.
#
# Unit: kein Ergebnis. Der Befehl fordert den Abbruch aller aktuellen Läufe an und gibt die Kontrolle zurück
# an den aufrufenden Code, es sei denn, er selbst wurde storniert. Arbeitsthreads werden anschließend bereinigt
# Auslösen ihrer Stornierungsprüfungen.

# Diese alternative Notation verwendet UO.Terminate mit einem Parameter subrutineName="all".
# Dies ist das Äquivalent von UO.TerminateAll().
# Die Zeichenfolge all ist ein spezieller Wert, nicht der Name der Prozedur, die deklariert werden muss. Abgesagt
# und EmergencyStop.
# Für den Notspielschlüssel verwenden Sie den einzeiligen Befehl aus dem ersten Beispiel: separate
# Für die Prozedur EmergencyStop selbst gilt das Verbot paralleler Abläufe.

SUB EmergencyStop()
    UO.Print('Stopping all Basic scripts')
    UO.Terminate('all')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Diese alternative Notation verwendet UO.Terminate mit einem Parameter subrutineName="all". Dies ist das Äquivalent von UO.TerminateAll().
- Die Zeichenfolge all ist ein spezieller Wert, nicht der Name der Prozedur, die deklariert werden muss. EmergencyStop wird ebenfalls gestrichen.
- Für den Notspielschlüssel verwenden Sie den einzeiligen Befehl aus dem ersten Beispiel: Die separate Prozedur EmergencyStop unterliegt ihrerseits dem Parallellaufverbot.

### Stoppen Sie den allgemeinen Betrieb, wenn ein erforderliches Objekt nicht mehr verfügbar ist

```vb
# Stoppen Sie den allgemeinen Betrieb, wenn ein erforderliches Objekt nicht mehr verfügbar ist
#
# Fordert einen Notstopp aller aktiven Basic-Skripte dieses Clients an: Einzelperson
# Prozeduren, reguläre Skripte, Autoload und integrierte Beispiele. Bricht ausstehende Starts ab
# Routinen, einschließlich derjenigen, die darauf warten, die Datei vorzubereiten und den Debugger neu zu starten, damit sie dies nicht tun
# begann nach dem Anhalten.
#
# Unit: kein Ergebnis. Der Befehl fordert den Abbruch aller aktuellen Läufe an und gibt die Kontrolle zurück
# an den aufrufenden Code, es sei denn, er selbst wurde storniert. Arbeitsthreads werden anschließend bereinigt
# Auslösen ihrer Stornierungsprüfungen.

# GetSerial speichert serial des benötigten Objekts, hier einen eigenen Rucksack. Exists=0
# bedeutet, dass dieses Objekt dem Client derzeit unbekannt ist.
# TerminateAll wird nur dann ohne Argumente aufgerufen, wenn die ausgewählte Bedingung verletzt ist. Diese Richtlinie
# Stoppt alle Vorgänge, nicht nur die Arbeit mit diesem Rucksack.
# Zunächst wird der Grund für den Stopp angezeigt. Sobald ein Löschungsantrag gestellt wird, wird auch das laufende Verfahren beendet;
# Mit der nächsten Aktion kann nicht gerechnet werden.

SUB GuardBackpack()
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) = 0 THEN
        UO.Print('Required backpack is unavailable: stopping all scripts')
        UO.TerminateAll()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetSerial speichert serial des benötigten Objekts, hier einen eigenen Rucksack. Exists=0 bedeutet, dass dieses Objekt dem Client derzeit unbekannt ist.
- TerminateAll wird nur dann ohne Argumente aufgerufen, wenn die ausgewählte Bedingung verletzt ist. Diese Richtlinie stoppt alle Vorgänge, nicht nur die Arbeit an einem bestimmten Rucksack.
- Zunächst wird der Grund für den Stopp angezeigt. Sobald ein Löschungsantrag gestellt wird, wird auch das laufende Verfahren beendet; Mit der nächsten Aktion kann nicht gerechnet werden.

---

[ru](API-UO-TerminateAll) · [en](API-UO-TerminateAll-en) · [uk](API-UO-TerminateAll-uk) · [de](API-UO-TerminateAll-de) · [fr](API-UO-TerminateAll-fr) · [it](API-UO-TerminateAll-it) · [es](API-UO-TerminateAll-es) · [zh-tw](API-UO-TerminateAll-zh-tw) · [ja](API-UO-TerminateAll-ja) · [ko](API-UO-TerminateAll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
