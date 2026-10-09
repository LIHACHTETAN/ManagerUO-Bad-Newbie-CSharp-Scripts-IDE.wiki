# UO.UsePrimaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Beschwört die Hauptfähigkeit der Waffe.

## Genaue Syntax

```text
UO.UsePrimaryAbility() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
- GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Beschwört die Hauptfähigkeit der Waffe.

UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. UsePrimaryAbility

UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UsePrimaryAbility`.

#### 3. UsePrimaryAbility

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `UsePrimaryAbility`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Beschwört die Hauptfähigkeit der Waffe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Beschwört die Hauptfähigkeit der Waffe.

    # Beschwört die Hauptfähigkeit der Waffe.
    UO.UsePrimaryAbility()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Beschwört die Hauptfähigkeit der Waffe.

### Explizite Option

```vb
# Explizite Option
#
# Beschwört die Hauptfähigkeit der Waffe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Rückgaberecht
    # es gibt kein Zeichen der Akzeptanz; Die aktive Fähigkeit wird gesondert geprüft.

    # UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.
    UO.Print(UO.GetWeaponAbilities())
    UO.UsePrimaryAbility()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Beschwört die Hauptfähigkeit der Waffe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.UsePrimaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-UsePrimaryAbility) · [en](API-UO-UsePrimaryAbility-en) · [uk](API-UO-UsePrimaryAbility-uk) · [de](API-UO-UsePrimaryAbility-de) · [fr](API-UO-UsePrimaryAbility-fr) · [it](API-UO-UsePrimaryAbility-it) · [es](API-UO-UsePrimaryAbility-es) · [zh-tw](API-UO-UsePrimaryAbility-zh-tw) · [ja](API-UO-UsePrimaryAbility-ja) · [ko](API-UO-UsePrimaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
