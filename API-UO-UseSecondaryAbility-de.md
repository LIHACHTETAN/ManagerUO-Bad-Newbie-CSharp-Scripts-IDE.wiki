# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Beschwört eine zusätzliche Waffenfähigkeit.

## Genaue Syntax

```text
UO.UseSecondaryAbility() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
- GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Beschwört eine zusätzliche Waffenfähigkeit.

UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `UseSecondaryAbility`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Beschwört eine zusätzliche Waffenfähigkeit.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Beschwört eine zusätzliche Waffenfähigkeit.

    # Beschwört eine zusätzliche Waffenfähigkeit.
    UO.UseSecondaryAbility()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Beschwört eine zusätzliche Waffenfähigkeit.

### Explizite Option

```vb
# Explizite Option
#
# Beschwört eine zusätzliche Waffenfähigkeit.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke.
    # Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

    # UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Beschwört eine zusätzliche Waffenfähigkeit.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
