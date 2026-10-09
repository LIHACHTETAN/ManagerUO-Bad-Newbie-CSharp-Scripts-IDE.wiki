# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder ändert die konstante Laufeinstellung des aktuellen Profils ClassicUO.

## Genaue Syntax

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## Parameter

- `enabled` — `0` deaktiviert den Dauerbetrieb; Jeder Wert ungleich Null schaltet es ein.

## Rückgabewert

Das Formular ohne Argumente gibt `1` zurück, wenn die Einstellung aktiviert ist, andernfalls `0`. Das Formular mit einem Argument gibt `Unit` zurück.

## Verhalten

- Der Wert wird aus dem aktuellen Profil gelesen. Die Installation ändert `AlwaysRun` und speichert das aktuelle Profil. Ohne aktives Profil gibt getter `0` zurück und setter meldet einen Fehler im Clientprotokoll und ändert die Einstellung nicht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. AlwaysRun

Liest oder ändert die konstante Laufeinstellung des aktuellen ClassicUO-Profils. Zu diesem Zeitpunkt werden `AlwaysRun` aufgerufen. Der Wert wird aus dem aktuellen Profil gelesen. Die Installation ändert `AlwaysRun` und speichert das aktuelle Profil. Ohne aktives Profil gibt getter `0` zurück und setter meldet einen Fehler im Client-Protokoll und ändert die Einstellung nicht.

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `AlwaysRun`.

#### 2. AlwaysRun

Die `AlwaysRun`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `AlwaysRun` aufgerufen.

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `AlwaysRun`.

#### 3. AlwaysRun

Die `AlwaysRun`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AlwaysRun`.

#### 4. AlwaysRun

Die `AlwaysRun`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AlwaysRun`.

Zusammenfassung der externen Befehle: Das Formular ohne Argumente gibt `1` zurück, wenn die Einstellung aktiviert ist, andernfalls `0`. Das Formular mit einem Argument gibt `Unit` zurück.


## Beispiele

### Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist.

```vb
# Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist.
#
# Liest oder ändert die konstante Laufeinstellung des aktuellen Profils ClassicUO.
#
# Das Formular ohne Argumente gibt `1` zurück, wenn die Einstellung aktiviert ist, andernfalls
# `0`. Das Formular mit einem Argument gibt `Unit` zurück.

SUB Main()
    # Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist.

    # Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist.
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist.

### Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen.

```vb
# Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen.
#
# Liest oder ändert die konstante Laufeinstellung des aktuellen Profils ClassicUO.
#
# Das Formular ohne Argumente gibt `1` zurück, wenn die Einstellung aktiviert ist, andernfalls
# `0`. Das Formular mit einem Argument gibt `Unit` zurück.

SUB Main()
    # Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen.

    # Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen.
    UO.AlwaysRun(1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen.

### Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist.

```vb
# Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist.
#
# Liest oder ändert die konstante Laufeinstellung des aktuellen Profils ClassicUO.
#
# Das Formular ohne Argumente gibt `1` zurück, wenn die Einstellung aktiviert ist, andernfalls
# `0`. Das Formular mit einem Argument gibt `Unit` zurück.

SUB Main()
    # Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist.

    # Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist.
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist.

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
