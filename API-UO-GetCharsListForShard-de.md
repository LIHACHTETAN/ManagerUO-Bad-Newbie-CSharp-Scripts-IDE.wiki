# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt die Charakternamen des aktuellen shard zurück, die dem Client bekannt sind.

## Genaue Syntax

```text
UO.GetCharsListForShard() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array-Zeilen. Es sind keine Namen bekannt und das aktuelle Zeichen ist ein leeres Array.

## Verhalten

- Die Managersitzung lautet SessionControl.Characters. standalone verwendet zuerst LastCharacterManager für account/server; Wenn die Liste leer ist, lesen Sie LoginScene.Characters ohne leere Namen. dann wird das aktuelle Player.Name als einziges Element verwendet.
- Dies sind lokal bekannte Namen; Der Befehl fordert keine vollständige Liste vom Server an und garantiert nicht die Aktualität des Caches.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Gibt die Charakternamen des aktuellen shard zurück, die dem Client bekannt sind. Zu diesem Zeitpunkt werden `GetCharactersForCurrentShard` aufgerufen. Die Managersitzung lautet SessionControl.Characters. standalone verwendet zuerst LastCharacterManager für account/server; Wenn die Liste leer ist, lesen Sie LoginScene.Characters ohne leere Namen. dann wird das aktuelle Player.Name als einziges Element verwendet. Dies sind lokal bekannte Namen; Der Befehl fordert keine vollständige Liste vom Server an und garantiert nicht die Aktualität des Caches.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 3. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 4. GetCharactersForCurrentShard

Die `GetCharactersForCurrentShard`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `ResolveProfileServerName` aufgerufen.

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetCharactersForCurrentShard`.

Ergebnis des externen Befehls: Array Zeilen. Es sind keine Namen bekannt und das aktuelle Zeichen ist ein leeres Array.


## Beispiele

### Namen drucken

```vb
# Namen drucken
#
# Gibt die Charakternamen des aktuellen shard zurück, die dem Client bekannt sind.
#
# Array-Zeilen. Es sind keine Namen bekannt und das aktuelle Zeichen ist ein leeres Array.

SUB Main()
    # Die Schleife arbeitet mit einem tatsächlichen Array bekannter Namen.

    # Die Schleife arbeitet mit einem tatsächlichen Array bekannter Namen.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Schleife arbeitet mit einem tatsächlichen Array bekannter Namen.

### Erster bekannter Name

```vb
# Erster bekannter Name
#
# Gibt die Charakternamen des aktuellen shard zurück, die dem Client bekannt sind.
#
# Array-Zeilen. Es sind keine Namen bekannt und das aktuelle Zeichen ist ein leeres Array.

SUB Main()
    # Der 0-Index wird nur für ein nicht leeres Array verwendet.

    # Der 0-Index wird nur für ein nicht leeres Array verwendet.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der 0-Index wird nur für ein nicht leeres Array verwendet.

### Anzahl der Namen

```vb
# Anzahl der Namen
#
# Gibt die Charakternamen des aktuellen shard zurück, die dem Client bekannt sind.
#
# Array-Zeilen. Es sind keine Namen bekannt und das aktuelle Zeichen ist ein leeres Array.

SUB Main()
    # Die Listengröße gibt nicht die Anzahl der Kontoslots auf dem Server an.

    # Die Listengröße gibt nicht die Anzahl der Kontoslots auf dem Server an.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Listengröße gibt nicht die Anzahl der Kontoslots auf dem Server an.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
