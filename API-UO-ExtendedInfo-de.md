# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.

## Genaue Syntax

```text
UO.ExtendedInfo() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## Verhalten

- Die Reihenfolge der Felder ist festgelegt. ClientPath und CurrentProfilePath sind Clientpfade. GameServerAddress und GameServerPort lesen global Settings.GlobalSettings.IP/Port: Dies ist eine konfigurierte Adresse, die nicht die tatsächliche peer-Managersitzung überprüft. Die Liste enthält kein Passwort und fordert den Server nicht zur Eingabe von Informationen auf. Vor der Auswahl eines Profils/einer Verbindung sind Leerwerte möglich.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück. Die Reihenfolge der Felder ist festgelegt. ClientPath und CurrentProfilePath sind Clientpfade. GameServerAddress und GameServerPort lesen global Settings.GlobalSettings.IP/Port: Dies ist eine konfigurierte Adresse, die nicht die tatsächliche peer-Managersitzung überprüft. Die Liste enthält kein Passwort und fordert den Server nicht zur Eingabe von Informationen auf. Vor der Auswahl eines Profils/einer Verbindung sind Leerwerte möglich.

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Externes Befehlsergebnis: Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].


## Beispiele

### Ausgabefelder

```vb
# Ausgabefelder
#
# Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Das Array enthält gemischte Typen, daher wird CStr verwendet.

    # Das Array enthält gemischte Typen, daher wird CStr verwendet.
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Array enthält gemischte Typen, daher wird CStr verwendet.

### Adresse und Hafen ausdrucken

```vb
# Adresse und Hafen ausdrucken
#
# Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Indizes 2 und 3 – Adresse und Port.

    # Indizes 2 und 3 – Adresse und Port.
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Indizes 2 und 3 – Adresse und Port.

### Profilpfad lesen

```vb
# Profilpfad lesen
#
# Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Der 1-Index ist CurrentProfilePath, nicht ClientPath.

    # Der 1-Index ist CurrentProfilePath, nicht ClientPath.
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der 1-Index ist CurrentProfilePath, nicht ClientPath.

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
