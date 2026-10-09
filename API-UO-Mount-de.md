# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Mounten des ausgewählten Mounts/Elements an.

## Genaue Syntax

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## Parameter

- `mount` — Optionale serial-Ziele. Ohne Argument wird LastTarget genommen. Dies ist ID, nicht graphic/type. Ein unter Spannung stehender mobile darf geladen und nicht weiter als eine Zelle entfernt sein; Der Gegenstand muss sich im Inventar des Charakters befinden (z. B. ethereal mount). Ein beliebiger Gegenstand im Inventar wird nicht montierbar: Der Server entscheidet.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Aufruf als separate Leitung, Ergebnis nicht mit 1/TRUE vergleichen. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

## Verhalten

- Der Befehl sendet eine Anfrage zur Verwendung des Protokollobjekts UO (0x06) ohne Mausemulation. Es umgeht den Common Interface Handler double-click: Bei war mode wird die Anfrage nicht durch einen Angriff ersetzt.
- Der Status des Mount wird aus der Schicht 25 gelesen. Es ändert sich nach den Serverdaten; Die Rückkehr vom Kommando bestätigt nicht den Abschluss der Landung/des Absteigens.
- Wiederholte mount/dismount-Anfragen werden vorübergehend zusammengeführt: Bis sich die Ebene ändert, sich das Zeichen ändert oder 5-Sekunden ablaufen, wird keine neue Anfrage gesendet. Dies schützt vor Duplikaten zwischen Skripten.
- Wenn der Charakter abwesend, nicht im Spiel oder wegen eines toten Charakters ist, wird die Anfrage nicht gesendet. Die endgültigen Regeln für Eigentum, Verfügbarkeit und Sitzplätze werden vom Server festgelegt.
- Wenn der Charakter bereits gemountet ist, das Ziel 0/self ist, zerstört, tot oder unter den angegebenen Bedingungen nicht verfügbar ist, wird die Anfrage nicht gesendet. Der am Boden liegende Gegenstand wird abgewiesen.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

Der Zweig Mount ruft die dedizierte Methode bridge.Mount auf.

Das gemeinsame UseObject/GameActions.DoubleClick wird nicht verwendet.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

Überträgt eine Anfrage für einen Game-Stream an den allgemeinen BasicMountController.

Der Controller prüft den Spieler, die Ebene, das Ziel und die ausstehende vorherige Anfrage.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

Merkt sich für eine gültige Anfrage das Zeichen/die aktuelle Ebene und die Zeit.

Übergibt serial an Send_DoubleClick – den Namen der 0x06-Paketfunktion. Die Ebene selbst ändert sich nicht.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

Das folgende Wartebeispiel ist zeitlich begrenzt und testet einen beobachtbaren Zustand. Der Server kann ausfallen.


## Beispiele

### Landung auf lasttarget ohne Parameter

```vb
# Landung auf lasttarget ohne Parameter
#
# Fordert das Mounten des ausgewählten Mounts/Elements an.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie auf einer separaten Leitung an, vergleichen Sie das Ergebnis nicht mit
# 1/TRUE. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

SUB Main()
    # Keine Argumente: LastTarget wird verwendet. Print bestätigt nicht die Zustimmung des Servers.

    # Wählen Sie zunächst Ihr Reittier als Spiel target aus.
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Keine Argumente: LastTarget wird verwendet. Print bestätigt nicht die Zustimmung des Servers.

### Übergeben Sie explizit ID und prüfen Sie die Ebene

```vb
# Übergeben Sie explizit ID und prüfen Sie die Ebene
#
# Fordert das Mounten des ausgewählten Mounts/Elements an.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie auf einer separaten Leitung an, vergleichen Sie das Ergebnis nicht mit
# 1/TRUE. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

SUB Main()
    # mount=target, die Zahl 25 bezieht sich auf die eigene Zeichenebene. Wenn Sie bereits fahren, neue Anfrage
    # nicht erforderlich.

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- mount=target, die Zahl 25 bezieht sich auf die eigene Zeichenebene. Wenn Sie bereits mitfahren, ist eine erneute Anfrage nicht erforderlich.

### Volle Funktion mit begrenzter Wartezeit

```vb
# Volle Funktion mit begrenzter Wartezeit
#
# Fordert das Mounten des ausgewählten Mounts/Elements an.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie auf einer separaten Leitung an, vergleichen Sie das Ergebnis nicht mit
# 1/TRUE. Überprüfen Sie die 25-Schicht, nachdem der Server antwortet.

SUB Main()
    # target - ID-Ziele. Eine Anfrage, dann warten Sie bis 20 für 50 ms. TRUE/FALSE gibt unser zurück
    # helper, UO.Mount selbst gibt Unit zurück.
    # FALSE bedeutet, dass die Ebene innerhalb dieses Zeitraums nicht erschienen ist; Eine verspätete Serverantwort ist weiterhin möglich.

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- target - ID-Ziele. Eine Anfrage, dann warten Sie bis 20 für 50 ms. TRUE/FALSE gibt unser helper zurück, UO.Mount selbst gibt Unit zurück.
- FALSE bedeutet, dass die Ebene innerhalb dieses Zeitraums nicht erschienen ist; Eine verspätete Serverantwort ist weiterhin möglich.

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
