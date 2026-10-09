# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.

## Genaue Syntax

```text
UO.GameServerIPString() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Settings.GlobalSettings.IP oder eine leere Zeichenfolge, wenn kein Wert vorhanden ist.

## Verhalten

- GameServerAddress im aktuellen bridge liest die globale Einstellung IP. Dabei handelt es sich weder um eine DNS/Netzwerk-Anfrage, noch wird die Adresse des tatsächlichen peer überprüft; Eine Manager-Sitzung kann über eigene Verbindungsparameter verfügen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients. GameServerAddress im aktuellen bridge liest die globale Einstellung IP. Dabei handelt es sich weder um eine DNS/Netzwerk-Anfrage, noch wird die Adresse des tatsächlichen peer überprüft; Eine Manager-Sitzung kann über eigene Verbindungsparameter verfügen.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Ergebnis des externen Befehls: String - Settings.GlobalSettings.IP oder eine leere Zeichenfolge, wenn kein Wert vorhanden ist.


## Beispiele

### Adresse lesen

```vb
# Adresse lesen
#
# Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.
#
# String – Settings.GlobalSettings.IP oder eine leere Zeichenfolge, wenn kein Wert vorhanden
# ist.

SUB Main()
    # Gibt die aktuelle globale Einstellung IP zurück.

    # Gibt die aktuelle globale Einstellung IP zurück.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Gibt die aktuelle globale Einstellung IP zurück.

### Überprüfen Sie die leere Adresse

```vb
# Überprüfen Sie die leere Adresse
#
# Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.
#
# String – Settings.GlobalSettings.IP oder eine leere Zeichenfolge, wenn kein Wert vorhanden
# ist.

SUB Main()
    # Ein leerer Wert weist auf keine Konfiguration und keinen gemessenen Netzwerkfehler hin.

    # Ein leerer Wert weist auf keine Konfiguration und keinen gemessenen Netzwerkfehler hin.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein leerer Wert weist auf keine Konfiguration und keinen gemessenen Netzwerkfehler hin.

### Foto speichern

```vb
# Foto speichern
#
# Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.
#
# String – Settings.GlobalSettings.IP oder eine leere Zeichenfolge, wenn kein Wert vorhanden
# ist.

SUB Main()
    # Die Variable speichert die beim ersten Aufruf erhaltene Zeichenfolge.

    # Die Variable speichert die beim ersten Aufruf erhaltene Zeichenfolge.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Variable speichert die beim ersten Aufruf erhaltene Zeichenfolge.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
