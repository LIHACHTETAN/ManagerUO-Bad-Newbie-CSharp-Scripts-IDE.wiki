# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.

## Genaue Syntax

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## Parameter

- `enabled` — Integer: 0 deaktiviert, jeder Wert ungleich Null aktiviert. Ohne Argument ist die Einstellung schreibgeschützt.

## Rückgabewert

Ohne Argument Integer 1/0; Das Formular mit einem Argument gibt Unit zurück.

## Verhalten

- Das Lesen ohne Profil ergibt 0. Ein Eintrag ohne Profil gibt einen Fehler aus; Wenn ein Profil vorhanden ist, ändert sich UseCircleOfTransparency und speichert das Profil. Dies ist eine visuelle Anpassung des Clients.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. CircleTrans

Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils. Zu diesem Zeitpunkt werden `CircleTrans` aufgerufen. Das Lesen ohne Profil ergibt 0. Ein Eintrag ohne Profil gibt einen Fehler aus; Wenn ein Profil vorhanden ist, ändert sich UseCircleOfTransparency und speichert das Profil. Dies ist eine visuelle Anpassung des Clients.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CircleTrans`.

#### 2. CircleTrans

Die `CircleTrans`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `CircleTrans` aufgerufen.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CircleTrans`.

#### 3. CircleTrans

Die `CircleTrans`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CircleTrans`.

#### 4. CircleTrans

Die `CircleTrans`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CircleTrans`.

Ergebnis des externen Befehls: Ohne Argument Integer 1/0; Das Formular mit einem Argument gibt Unit zurück.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.
#
# Ohne Argument Integer 1/0; Das Formular mit einem Argument gibt Unit zurück.

SUB Main()
    # Das Lesen verändert das Profil nicht.

    # Das Lesen verändert das Profil nicht.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Lesen verändert das Profil nicht.

### Transparenz aktivieren

```vb
# Transparenz aktivieren
#
# Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.
#
# Ohne Argument Integer 1/0; Das Formular mit einem Argument gibt Unit zurück.

SUB Main()
    # Bei der Aufnahme bleibt der Transparenzkreis eingeschaltet.

    # Bei der Aufnahme bleibt der Transparenzkreis eingeschaltet.
    UO.CircleTrans(1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bei der Aufnahme bleibt der Transparenzkreis eingeschaltet.

### Vorherigen Wert wiederherstellen

```vb
# Vorherigen Wert wiederherstellen
#
# Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.
#
# Ohne Argument Integer 1/0; Das Formular mit einem Argument gibt Unit zurück.

SUB Main()
    # Das gespeicherte Flag wird nach einer vorübergehenden Änderung der Einstellung
    # wiederhergestellt.

    # Das gespeicherte Flag wird nach einer vorübergehenden Änderung der Einstellung wiederhergestellt.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gespeicherte Flag wird nach einer vorübergehenden Änderung der Einstellung wiederhergestellt.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
