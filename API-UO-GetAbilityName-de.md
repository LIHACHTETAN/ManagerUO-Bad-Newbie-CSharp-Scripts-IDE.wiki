# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den Namen der Fähigkeit einer Waffe aus ihrem ID-Verzeichnis zurück.

## Genaue Syntax

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## Parameter

- `abilityId` — Integer: Die ID-Indizierung beginnt bei 1; bridge liest AbilityData.Abilities[abilityId-1].

## Rückgabewert

String Verzeichnisname. Für ID kleiner als 1 oder größer als die Verzeichnislänge wird eine leere Zeichenfolge zurückgegeben.

## Verhalten

- Der Messwert ist lokal und aktiviert die Fähigkeit nicht. ID des Katalogs bedeutet nicht, dass die Fähigkeit in der aktuellen Waffe vorhanden ist.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetAbilityName

Gibt den Namen der Fähigkeit einer Waffe aus ihrem ID-Verzeichnis zurück. Zu diesem Zeitpunkt werden `GetAbilityName` aufgerufen. Der Messwert ist lokal und aktiviert die Fähigkeit nicht. ID des Katalogs bedeutet nicht, dass die Fähigkeit in der aktuellen Waffe vorhanden ist.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetAbilityName`.

#### 2. GetAbilityName

Die `GetAbilityName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetAbilityName`.

Ergebnis des externen Befehls: String Verzeichnisname. Für ID kleiner als 1 oder größer als die Verzeichnislänge wird eine leere Zeichenfolge zurückgegeben.


## Beispiele

### Vorname

```vb
# Vorname
#
# Gibt den Namen der Fähigkeit einer Waffe aus ihrem ID-Verzeichnis zurück.
#
# String Verzeichnisname. Für ID kleiner als 1 oder größer als die Verzeichnislänge wird eine
# leere Zeichenfolge zurückgegeben.

SUB Main()
    # ID 1 entspricht dem ersten Verzeichniselement.

    # ID 1 entspricht dem ersten Verzeichniselement.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ID 1 entspricht dem ersten Verzeichniselement.

### Umgekehrte Auflösung

```vb
# Umgekehrte Auflösung
#
# Gibt den Namen der Fähigkeit einer Waffe aus ihrem ID-Verzeichnis zurück.
#
# String Verzeichnisname. Für ID kleiner als 1 oder größer als die Verzeichnislänge wird eine
# leere Zeichenfolge zurückgegeben.

SUB Main()
    # Der Name wird basierend auf dem vom Resolver gefundenen ID zurückgegeben.

    # Der Name wird basierend auf dem vom Resolver gefundenen ID zurückgegeben.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Name wird basierend auf dem vom Resolver gefundenen ID zurückgegeben.

### Ungültiges ID

```vb
# Ungültiges ID
#
# Gibt den Namen der Fähigkeit einer Waffe aus ihrem ID-Verzeichnis zurück.
#
# String Verzeichnisname. Für ID kleiner als 1 oder größer als die Verzeichnislänge wird eine
# leere Zeichenfolge zurückgegeben.

SUB Main()
    # ID 0 gibt einen String der Länge 0 zurück.

    # ID 0 gibt einen String der Länge 0 zurück.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ID 0 gibt einen String der Länge 0 zurück.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
