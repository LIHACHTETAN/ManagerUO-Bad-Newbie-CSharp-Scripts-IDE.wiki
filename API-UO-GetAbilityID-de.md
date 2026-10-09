# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löst den Namen oder die Nummernzeichenfolge einer Waffenfähigkeit im ID-Clientverzeichnis auf.

## Genaue Syntax

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## Parameter

- `abilityName` — String: Name AbilityData, Name enum Ability oder Dezimalzahl ID. Leerzeichen/Satzzeichen werden beim Vergleich von Namen entfernt und die Groß-/Kleinschreibung wird nicht beachtet.

## Rückgabewert

Integer 1..AbilityData.Abilities.Length – bekannte Fähigkeit; 0 – unbekannter Name, leere normalisierte Zeichenfolge oder numerischer Wert ID außerhalb des Verzeichnisses.

## Verhalten

- ResolveClassicUOAbilityId analysiert zuerst die Dezimalzahl int und vergleicht dann die normalisierten Verzeichnisnamen und enum. Der Befehl aktiviert weder die Fähigkeit noch prüft er die Kompatibilität mit der aktuellen Waffe.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetAbilityID

Löst den Namen oder die Nummernzeichenfolge einer Waffenfähigkeit im ID-Clientverzeichnis auf. Zu diesem Zeitpunkt werden `ResolveAbility` aufgerufen. ResolveClassicUOAbilityId analysiert zuerst die Dezimalzahl int und vergleicht dann die normalisierten Verzeichnisnamen und enum. Der Befehl aktiviert weder die Fähigkeit noch prüft er die Kompatibilität mit der aktuellen Waffe.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetAbilityID`.

#### 2. ResolveAbility

Die `ResolveAbility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

Die `ResolveClassicUOAbilityId`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ResolveClassicUOAbilityId`.

Ergebnis des externen Befehls: Integer 1..AbilityData.Abilities.Length - bekannte Fähigkeit; 0 – unbekannter Name, leere normalisierte Zeichenfolge oder numerischer Wert ID außerhalb des Verzeichnisses.


## Beispiele

### Namen auflösen

```vb
# Namen auflösen
#
# Löst den Namen oder die Nummernzeichenfolge einer Waffenfähigkeit im ID-Clientverzeichnis auf.
#
# Integer 1..AbilityData.Abilities.Length – bekannte Fähigkeit; 0 – unbekannter Name, leere
# normalisierte Zeichenfolge oder numerischer Wert ID außerhalb des Verzeichnisses.

SUB Main()
    # Die Zahl stellt ID des Katalogs dar, nicht die Nutzung der Fähigkeit.

    # Die Zahl stellt ID des Katalogs dar, nicht die Nutzung der Fähigkeit.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Zahl stellt ID des Katalogs dar, nicht die Nutzung der Fähigkeit.

### Zahlenzeichenfolge

```vb
# Zahlenzeichenfolge
#
# Löst den Namen oder die Nummernzeichenfolge einer Waffenfähigkeit im ID-Clientverzeichnis auf.
#
# Integer 1..AbilityData.Abilities.Length – bekannte Fähigkeit; 0 – unbekannter Name, leere
# normalisierte Zeichenfolge oder numerischer Wert ID außerhalb des Verzeichnisses.

SUB Main()
    # Die Zeichenfolge 1 durchläuft den numerischen Pfad des Resolvers.

    # Die Zeichenfolge 1 durchläuft den numerischen Pfad des Resolvers.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Zeichenfolge 1 durchläuft den numerischen Pfad des Resolvers.

### Unbekannter Name

```vb
# Unbekannter Name
#
# Löst den Namen oder die Nummernzeichenfolge einer Waffenfähigkeit im ID-Clientverzeichnis auf.
#
# Integer 1..AbilityData.Abilities.Length – bekannte Fähigkeit; 0 – unbekannter Name, leere
# normalisierte Zeichenfolge oder numerischer Wert ID außerhalb des Verzeichnisses.

SUB Main()
    # Ein fehlender Name gibt 0 zurück.

    # Ein fehlender Name gibt 0 zurück.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein fehlender Name gibt 0 zurück.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
