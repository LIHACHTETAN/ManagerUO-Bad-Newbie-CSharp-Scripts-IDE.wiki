# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht berücksichtigt wird JournalManager.

## Genaue Syntax

```text
UO.ClearChatUserIgnore() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Durch das Entfernen von Filtern werden weder Verlaufseinträge gelöscht noch AddJournalIgnore-Textfilter aufgehoben.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht beachtet wird JournalManager. Zu diesem Zeitpunkt werden `ClearChatUserIgnore` aufgerufen. Durch das Entfernen von Filtern werden weder Verlaufseinträge gelöscht noch AddJournalIgnore-Textfilter aufgehoben.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

Die `ClearChatUserIgnore`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

Die `ClearYokoIgnoredUsers`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; Funktion `ClearYokoIgnoredUsers`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht
# berücksichtigt wird JournalManager.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht
    # berücksichtigt wird JournalManager.

    # Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht berücksichtigt wird JournalManager.
    UO.ClearChatUserIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht berücksichtigt wird JournalManager.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht
# berücksichtigt wird JournalManager.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Erlauben Sie die erneute Anzeige von Nachrichten im Namen von Vendor.

    # Erlauben Sie die erneute Anzeige von Nachrichten im Namen von Vendor.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Erlauben Sie die erneute Anzeige von Nachrichten im Namen von Vendor.

### Nachreinigung

```vb
# Nachreinigung
#
# Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht
# berücksichtigt wird JournalManager.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
