# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Namen der aktivierten Kampffähigkeit Ihres Charakters.

## Genaue Syntax

```text
UO.GetActiveAbility() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String ist der englische Name der aktivierten Fähigkeit, zum Beispiel Armor Ignore. Zeichenfolge "0", wenn keine Fähigkeit aktiviert ist oder ein Charakter fehlt. Dabei handelt es sich weder um Integer 0 noch um ID-Fähigkeiten, noch handelt es sich um eine Bestätigung eines erfolgreichen Treffers.

## Verhalten

- Die PrimaryAbility/SecondaryAbility-Flags des aktuellen Zeichens werden gelesen. Wenn beide aktiv sind, wird die primäre Fähigkeit gewählt. Das Aktivitätskennzeichen wird von der Nummer entfernt, bevor der Name gesucht wird.
- Daten werden lokal gelesen; getter selbst aktiviert die Fähigkeit nicht und verbraucht kein Mana. Nach dem Angriff kann der Server die Aktivierung entfernen.
- Primärverzeichnis: 

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest den Namen der aktivierten Kampffähigkeit Ihres Charakters. Zu diesem Zeitpunkt werden `GetActiveAbility` aufgerufen. Die PrimaryAbility/SecondaryAbility-Flags des aktuellen Zeichens werden gelesen. Wenn beide aktiv sind, wird die primäre Fähigkeit gewählt. Das Aktivitätskennzeichen wird von der Nummer entfernt, bevor der Name gesucht wird. Daten werden lokal gelesen; getter selbst aktiviert die Fähigkeit nicht und verbraucht kein Mana. Nach dem Angriff kann der Server die Aktivierung entfernen. Primärverzeichnis: 

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

Die `GetActiveAbility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetActiveAbility`.

Zusammenfassung der externen Befehle: String ist der englische Name der aktivierten Fähigkeit, zum Beispiel Armor Ignore. Zeichenfolge "0", wenn keine Fähigkeit aktiviert ist oder ein Charakter fehlt. Dabei handelt es sich weder um Integer 0 noch um ID-Fähigkeiten, noch handelt es sich um eine Bestätigung eines erfolgreichen Treffers.


## Beispiele

### Zeigen Sie aktive Fähigkeiten

```vb
# Zeigen Sie aktive Fähigkeiten
#
# Liest den Namen der aktivierten Kampffähigkeit Ihres Charakters.
#
# String ist der englische Name der aktivierten Fähigkeit, zum Beispiel Armor Ignore.
# Zeichenfolge "0", wenn keine Fähigkeit aktiviert ist oder ein Charakter fehlt. Dabei handelt
# es sich weder um Integer 0 noch um ID-Fähigkeiten, noch handelt es sich um eine Bestätigung
# eines erfolgreichen Treffers.

SUB Main()
    # Es gibt keine Argumente; Der Charakter des aktuellen Clients wird gelesen.
    # Erfolgt keine Aktivierung, wird die Zeichenfolge 0 ausgegeben.

    # Es gibt keine Argumente; Der Charakter des aktuellen Clients wird gelesen.
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; Der Charakter des aktuellen Clients wird gelesen.
- Erfolgt keine Aktivierung, wird die Zeichenfolge 0 ausgegeben.

### Aktiviere eine Primärfähigkeit nur, wenn keine aktive Fähigkeit vorhanden ist

```vb
# Aktiviere eine Primärfähigkeit nur, wenn keine aktive Fähigkeit vorhanden ist
#
# Liest den Namen der aktivierten Kampffähigkeit Ihres Charakters.
#
# String ist der englische Name der aktivierten Fähigkeit, zum Beispiel Armor Ignore.
# Zeichenfolge "0", wenn keine Fähigkeit aktiviert ist oder ein Charakter fehlt. Dabei handelt
# es sich weder um Integer 0 noch um ID-Fähigkeiten, noch handelt es sich um eine Bestätigung
# eines erfolgreichen Treffers.

SUB Main()
    # Der Vergleich erfolgt mit der Zeichenfolge 0. UsePrimaryAbility wird separat aufgerufen.
    # Dies ist eine Aktivierungsanfrage, kein Beweis für einen erfolgreichen Strike. Die
    # Verfügbarkeit hängt von den Waffen und den Serverregeln ab.

    # Der Vergleich erfolgt mit der Zeichenfolge 0. UsePrimaryAbility wird separat aufgerufen.
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Vergleich erfolgt mit der Zeichenfolge 0. UsePrimaryAbility wird separat aufgerufen.
- Dies ist eine Aktivierungsanfrage, kein Beweis für einen erfolgreichen Strike. Die Verfügbarkeit hängt von den Waffen und den Serverregeln ab.

### Namen in ID-Fähigkeit umwandeln

```vb
# Namen in ID-Fähigkeit umwandeln
#
# Liest den Namen der aktivierten Kampffähigkeit Ihres Charakters.
#
# String ist der englische Name der aktivierten Fähigkeit, zum Beispiel Armor Ignore.
# Zeichenfolge "0", wenn keine Fähigkeit aktiviert ist oder ein Charakter fehlt. Dabei handelt
# es sich weder um Integer 0 noch um ID-Fähigkeiten, noch handelt es sich um eine Bestätigung
# eines erfolgreichen Treffers.

SUB Main()
    # GetAbilityID erhält den von getter zurückgegebenen Namen.
    # ID Fähigkeit ist es nicht serial Waffe oder Charakter. Zunächst wird das Fehlen einer aktiven
    # Fähigkeit ausgeschlossen.

    # GetAbilityID erhält den von getter zurückgegebenen Namen.
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetAbilityID erhält den von getter zurückgegebenen Namen.
- ID Fähigkeit ist es nicht serial Waffe oder Charakter. Zunächst wird das Fehlen einer aktiven Fähigkeit ausgeschlossen.

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
