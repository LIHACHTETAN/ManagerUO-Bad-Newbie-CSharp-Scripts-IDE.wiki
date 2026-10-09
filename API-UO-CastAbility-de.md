# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schaltet die ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes Aufrufen einer bereits ausgewählten Fähigkeit wird die Auswahl entfernt.

## Genaue Syntax

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## Parameter

- `abilityName` — Fähigkeitsname oder Nummernzeichenfolge aufgelöst durch ResolveClassicUOAbilityId; der unbekannte Wert ergibt 0.
- `abilityId` — Integer von 1 bis Kataloglänge AbilityData.Abilities; Die Fähigkeit muss mit dem primary oder secondary des aktuellen Charakters übereinstimmen.

## Rückgabewert

Integer 1 – der Client hat die aktuelle primary/secondary-Fähigkeit aufgerufen; 0 – kein Charakter, unbekannter ID oder die Fähigkeit passt nicht zur aktuellen Waffe.

## Verhalten

- 1 beschreibt die Annahme einer Client-Anfrage und nicht einen erfolgreichen Treffer oder Ressourcenverbrauch durch den Server. ID, das nicht die aktuelle Fähigkeit primary/secondary ist, gibt 0 zurück, selbst wenn es im Katalog enthalten ist.
- GameActions.UsePrimaryAbility/UseSecondaryAbility prüft das 0x80-Bit. Wenn das Bit deaktiviert ist, deaktivieren Sie die andere Option und senden Sie die ausgewählte Fähigkeit. Wenn es bereits eingeschaltet ist, senden Sie ID 0, um es auszuschalten. Dann wird das Bit umgeschaltet. Die Rückgabe von 1 bestätigt den Aufruf an diesen Client-Zweig, einschließlich des Herunterfahrens.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. UseAbility

Aktiviert die ausgewählte Fähigkeit der aktuellen Waffe; Beide Formen verwenden dasselbe UseAbility wie UO.UseAbility. Zu diesem Zeitpunkt werden `ResolveAbility` und `UseAbility` aufgerufen. 1 beschreibt die Annahme einer Client-Anfrage und nicht einen erfolgreichen Treffer oder Ressourcenverbrauch durch den Server. ID, das nicht die aktuelle Fähigkeit primary/secondary ist, gibt 0 zurück, selbst wenn es im Katalog enthalten ist.

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UseAbility`.

#### 2. UseAbility

Die `UseAbility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `UseAbility` aufgerufen.

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UseAbility`.

#### 3. ResolveAbility

Die `ResolveAbility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ResolveAbility`.

#### 4. UseAbility

Die `UseAbility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseAbility`.

#### 5. ResolveClassicUOAbilityId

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

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility prüft das 0x80-Bit. Wenn das Bit deaktiviert ist, deaktivieren Sie die andere Option und senden Sie die ausgewählte Fähigkeit. Wenn es bereits eingeschaltet ist, senden Sie ID 0, um es auszuschalten. Dann wird das Bit umgeschaltet. Die Rückgabe von 1 bestätigt den Aufruf an diesen Client-Zweig, einschließlich des Herunterfahrens.

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility prüft das 0x80-Bit. Wenn das Bit deaktiviert ist, deaktivieren Sie die andere Option und senden Sie die ausgewählte Fähigkeit. Wenn es bereits eingeschaltet ist, senden Sie ID 0, um es auszuschalten. Dann wird das Bit umgeschaltet. Die Rückgabe von 1 bestätigt den Aufruf an diesen Client-Zweig, einschließlich des Herunterfahrens.

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `UseSecondaryAbility`.

Ergebnis des externen Befehls: Integer 1 – der Client hat die aktuelle primary/secondary-Fähigkeit aufgerufen; 0 – kein Charakter, unbekannter ID oder die Fähigkeit passt nicht zur aktuellen Waffe.


## Beispiele

### Fähigkeitsname auflösen

```vb
# Fähigkeitsname auflösen
#
# Schaltet die ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes
# Aufrufen einer bereits ausgewählten Fähigkeit wird die Auswahl entfernt.
#
# Integer 1 – der Client hat die aktuelle primary/secondary-Fähigkeit aufgerufen; 0 – kein
# Charakter, unbekannter ID oder die Fähigkeit passt nicht zur aktuellen Waffe.

SUB Main()
    # Die Verfügbarkeit im Katalog ist unabhängig vom Waffen-Matching.

    # Die Verfügbarkeit im Katalog ist unabhängig vom Waffen-Matching.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Verfügbarkeit im Katalog ist unabhängig vom Waffen-Matching.

### Rufen Sie beim Namen an

```vb
# Rufen Sie beim Namen an
#
# Schaltet die ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes
# Aufrufen einer bereits ausgewählten Fähigkeit wird die Auswahl entfernt.
#
# Integer 1 – der Client hat die aktuelle primary/secondary-Fähigkeit aufgerufen; 0 – kein
# Charakter, unbekannter ID oder die Fähigkeit passt nicht zur aktuellen Waffe.

SUB Main()
    # Der Name wird zu ID aufgelöst und mit der aktuellen Waffe verglichen.

    # Der Name wird zu ID aufgelöst und mit der aktuellen Waffe verglichen.
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Name wird zu ID aufgelöst und mit der aktuellen Waffe verglichen.

### Ungültiges ID

```vb
# Ungültiges ID
#
# Schaltet die ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes
# Aufrufen einer bereits ausgewählten Fähigkeit wird die Auswahl entfernt.
#
# Integer 1 – der Client hat die aktuelle primary/secondary-Fähigkeit aufgerufen; 0 – kein
# Charakter, unbekannter ID oder die Fähigkeit passt nicht zur aktuellen Waffe.

SUB Main()
    # Null liegt außerhalb des Verzeichnisses und gibt ohne Aktivierung 0 zurück.

    # Null liegt außerhalb des Verzeichnisses und gibt ohne Aktivierung 0 zurück.
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Null liegt außerhalb des Verzeichnisses und gibt ohne Aktivierung 0 zurück.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
