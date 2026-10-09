# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt alle Textfilter JournalManager.

## Genaue Syntax

```text
UO.ClearJournalIgnore() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Durch das Entfernen von Filtern werden weder der Verlauf gelöscht noch AddChatUserIgnore-Namensfilter aufgehoben.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt alle JournalManager-Textfilter. Zu diesem Zeitpunkt werden `ClearJournalIgnore` aufgerufen. Durch das Entfernen von Filtern werden weder der Verlauf gelöscht noch AddChatUserIgnore-Namensfilter aufgehoben.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

Die `ClearJournalIgnore`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

Die `ClearYokoIgnoredText`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; Funktion `ClearYokoIgnoredText`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Entfernt alle Textfilter JournalManager.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Entfernt alle Textfilter JournalManager.

    # Entfernt alle Textfilter JournalManager.
    UO.ClearJournalIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Entfernt alle Textfilter JournalManager.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Entfernt alle Textfilter JournalManager.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Lassen Sie den Text You see erneut anzeigen.

    # Lassen Sie den Text You see erneut anzeigen.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Lassen Sie den Text You see erneut anzeigen.

### Nachreinigung

```vb
# Nachreinigung
#
# Entfernt alle Textfilter JournalManager.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
