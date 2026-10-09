# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Absteigen an, wenn der Charakter derzeit bestiegen ist.

## Genaue Syntax

```text
UO.Dismount() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Aufruf als separate Leitung, Ergebnis nicht mit 1/TRUE vergleichen. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

## Verhalten

- Der Befehl sendet eine Anfrage zur Verwendung des Protokollobjekts UO (0x06) ohne Mausemulation. Es umgeht den Common Interface Handler double-click: Bei war mode wird die Anfrage nicht durch einen Angriff ersetzt.
- Der Status des Mount wird aus der Schicht 25 gelesen. Es ändert sich nach den Serverdaten; Die Rückkehr vom Kommando bestätigt nicht den Abschluss der Landung/des Absteigens.
- Wiederholte mount/dismount-Anfragen werden vorübergehend zusammengeführt: Bis sich die Ebene ändert, sich das Zeichen ändert oder 5-Sekunden ablaufen, wird keine neue Anfrage gesendet. Dies schützt vor Duplikaten zwischen Skripten.
- Wenn der Charakter abwesend, nicht im Spiel oder wegen eines toten Charakters ist, wird die Anfrage nicht gesendet. Die endgültigen Regeln für Eigentum, Verfügbarkeit und Sitzplätze werden vom Server festgelegt.
- Wenn die Ebene 25 leer ist, gibt es keine Abfrage und paperdoll wird nicht geöffnet. Utility boat item mit graphic 0x3E96 zählt nicht als normales Reittier für dieses Team.
- UO.Exec("dismount") ruft denselben Handler auf und verwendet denselben Wiedergabeschutz. Sie können in der Zeile dismount keine Parameter übergeben: Ein zusätzliches Argument verursacht einen Fehler und sendet die Anfrage nicht.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

Der Zweig Dismount ruft die dedizierte Methode bridge.Dismount auf.

Das gemeinsame UseObject/GameActions.DoubleClick wird nicht verwendet.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

Überträgt eine Anfrage für einen Game-Stream an den allgemeinen BasicMountController.

Der Controller prüft den Spieler, die Ebene, das Ziel und die ausstehende vorherige Anfrage.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

Merkt sich für eine gültige Anfrage das Zeichen/die aktuelle Ebene und die Zeit.

Übergibt serial an Send_DoubleClick – den Namen der 0x06-Paketfunktion. Die Ebene selbst ändert sich nicht.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

Das folgende Wartebeispiel ist zeitlich begrenzt und testet einen beobachtbaren Zustand. Der Server kann ausfallen.


## Beispiele

### Abstieg beantragen

```vb
# Abstieg beantragen
#
# Fordert das Absteigen an, wenn der Charakter derzeit bestiegen ist.
#
# Unit – Es gibt keinen Rückgabewert. Aufruf als separate Leitung, Ergebnis nicht mit 1/TRUE
# vergleichen. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

SUB Main()
    # Es gibt keine Parameter. Es gibt auch keinen Rückgabewert.

    # Wenn die 25-Schicht leer ist, sendet der Befehl nichts.
    UO.Dismount()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter. Es gibt auch keinen Rückgabewert.

### Überprüfen Sie vor der Anfrage die Verfügbarkeit des Montageartikels

```vb
# Überprüfen Sie vor der Anfrage die Verfügbarkeit des Montageartikels
#
# Fordert das Absteigen an, wenn der Charakter derzeit bestiegen ist.
#
# Unit – Es gibt keinen Rückgabewert. Aufruf als separate Leitung, Ergebnis nicht mit 1/TRUE
# vergleichen. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

SUB Main()
    # ridden – ID des Layer-Elements, nicht das Ziel für den erneuten Aufruf von Mount. Dismount
    # akzeptiert keine Argumente.

    # ridden – ID des Layer-Elements, nicht das Ziel für den erneuten Aufruf von Mount. Dismount akzeptiert keine Argumente.
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ridden – ID des Layer-Elements, nicht das Ziel für den erneuten Aufruf von Mount. Dismount akzeptiert keine Argumente.

### Schließe die Wartefunktion für leere Ebenen ab

```vb
# Schließe die Wartefunktion für leere Ebenen ab
#
# Fordert das Absteigen an, wenn der Charakter derzeit bestiegen ist.
#
# Unit – Es gibt keinen Rückgabewert. Aufruf als separate Leitung, Ergebnis nicht mit 1/TRUE
# vergleichen. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

SUB Main()
    # Helper gibt TRUE zurück, wenn die Ebene bereits leer ist oder innerhalb der Erwartung leer
    # wurde. Es wird nicht mehr als eine Anfrage gesendet.
    # Dies ist eine Überprüfung des Client-Status nach der Serverantwort, nicht des Rückgabewerts
    # von UO.Dismount.

    # Helper gibt TRUE zurück, wenn die Ebene bereits leer ist oder innerhalb der Erwartung leer wurde. Es wird nicht mehr als eine Anfrage gesendet.
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Helper gibt TRUE zurück, wenn die Ebene bereits leer ist oder innerhalb der Erwartung leer wurde. Es wird nicht mehr als eine Anfrage gesendet.
- Dies ist eine Überprüfung des Client-Status nach der Serverantwort, nicht des Rückgabewerts von UO.Dismount.

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
