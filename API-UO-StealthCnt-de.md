# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den lokalen Stealth-Offset-Zähler des Charakters.

## Genaue Syntax

```text
UO.StealthCnt() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – kumulierte Menge an max(abs(deltaX),abs(deltaY)) zwischen Aufrufen bei IsHidden. Dies ist keine garantierte Anzahl von stealth-Serverschritten oder eine verbleibende Grenze.

## Verhalten

- Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und der aktuelle X/Y (oder -1) gespeichert. Im Stealth-Modus wird ein Vergleich mit zuvor gespeicherten X/Y durchgeführt, ein Versatz hinzugefügt und die Koordinaten aktualisiert.
- Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Durch Ändern von Z ohne X/Y wird der Zähler nicht erhöht.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. StealthCnt

Liest den lokalen Stealth-Offset-Zähler des Charakters.

Integer – kumulierte Menge an max(abs(deltaX),abs(deltaY)) zwischen Aufrufen bei IsHidden. Dies ist keine garantierte Anzahl von stealth-Serverschritten oder eine verbleibende Grenze.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StealthCnt`.

Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Durch Ändern von Z ohne X/Y wird der Zähler nicht erhöht.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest den lokalen Stealth-Offset-Zähler des Charakters.
#
# Integer – kumulierte Menge an max(abs(deltaX),abs(deltaY)) zwischen Aufrufen bei IsHidden. Das ist nicht der Fall
# garantierte Anzahl an Serverschritten stealth und keine verbleibende Begrenzung.

Sub Main()
    # Liest den lokalen Stealth-Offset-Zähler des Charakters.

    # Liest den lokalen Stealth-Offset-Zähler des Charakters.
    UO.Print(UO.StealthCnt())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den lokalen Stealth-Offset-Zähler des Charakters.

### Explizite Option

```vb
# Explizite Option
#
# Liest den lokalen Stealth-Offset-Zähler des Charakters.
#
# Integer – kumulierte Menge an max(abs(deltaX),abs(deltaY)) zwischen Aufrufen bei IsHidden. Das ist nicht der Fall
# garantierte Anzahl an Serverschritten stealth und keine verbleibende Begrenzung.

Sub Main()
    # Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und der aktuelle X/Y (oder -1) gespeichert.
    # Bei Stealth wird ein Vergleich mit zuvor gespeicherten X/Y durchgeführt, ein Offset hinzugefügt und Aktualisierungen vorgenommen
    # Koordinaten.

    # Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und der aktuelle X/Y (oder -1) gespeichert. Im Stealth-Modus wird ein Vergleich mit zuvor gespeicherten X/Y durchgeführt, ein Versatz hinzugefügt und die Koordinaten aktualisiert.
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und der aktuelle X/Y (oder -1) gespeichert. Im Stealth-Modus wird ein Vergleich mit zuvor gespeicherten X/Y durchgeführt, ein Versatz hinzugefügt und die Koordinaten aktualisiert.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest den lokalen Stealth-Offset-Zähler des Charakters.
#
# Integer – kumulierte Menge an max(abs(deltaX),abs(deltaY)) zwischen Aufrufen bei IsHidden. Das ist nicht der Fall
# garantierte Anzahl an Serverschritten stealth und keine verbleibende Begrenzung.

Sub Main()
    # Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden;
    # Durch Ändern von Z ohne X/Y wird der Zähler nicht erhöht.

    # Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Durch Ändern von Z ohne X/Y wird der Zähler nicht erhöht.
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Durch Ändern von Z ohne X/Y wird der Zähler nicht erhöht.

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
