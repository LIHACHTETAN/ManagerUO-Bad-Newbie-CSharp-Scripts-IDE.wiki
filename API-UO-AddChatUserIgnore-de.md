# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter arbeitet auf diesem Client und sendet keine Anfrage an den Server.

## Genaue Syntax

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## Parameter

- `UserName` — Name des Absenders protokollieren. Ein Wert, der leer ist oder Leerzeichen enthält, wird ignoriert. Randräume werden entfernt.

## Rückgabewert

`Unit`. Der Befehl gibt keine erfolgreiche Hinzufügung zurück.

## Verhalten

- Beim Vergleich des Absendernamens wird die Groß-/Kleinschreibung nicht beachtet. Nachrichten von einem übereinstimmenden Namen werden von einem lokalen Protokollfilter ausgeblendet; Dadurch wird kein Spieler auf dem Server blockiert. `UO.ClearChatUserIgnore()` löscht die gesamte lokale Namensliste. Durch das Löschen des Filters werden Datensätze, die bereits von der Anzeige ausgeschlossen wurden, nicht wiederhergestellt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter arbeitet auf diesem Client und sendet keine Anfrage an den Server. Zu diesem Zeitpunkt werden `AddChatUserIgnore` aufgerufen. Beim Vergleich des Absendernamens wird die Groß-/Kleinschreibung nicht beachtet. Nachrichten von einem übereinstimmenden Namen werden von einem lokalen Protokollfilter ausgeblendet; Dadurch wird kein Spieler auf dem Server blockiert. `UO.ClearChatUserIgnore()` löscht die gesamte lokale Namensliste. Durch das Löschen des Filters werden Datensätze, die bereits von der Anzeige ausgeschlossen wurden, nicht wiederhergestellt.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

Die `AddChatUserIgnore`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

Die `AddYokoIgnoredUser`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; Funktion `AddYokoIgnoredUser`.

#### 4. ShouldDisplay

Die `ShouldDisplay`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; Funktion `ShouldDisplay`.

Externes Befehlsergebnis: `Unit`. Der Befehl gibt keine erfolgreiche Hinzufügung zurück.


## Beispiele

### Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden.

```vb
# Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden.
#
# Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter
# arbeitet auf diesem Client und sendet keine Anfrage an den Server.
#
# `Unit`. Der Befehl gibt keine erfolgreiche Hinzufügung zurück.

SUB Main()
    # Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden.

    # Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden.

### Übergeben Sie den Namen über eine String-Variable.

```vb
# Übergeben Sie den Namen über eine String-Variable.
#
# Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter
# arbeitet auf diesem Client und sendet keine Anfrage an den Server.
#
# `Unit`. Der Befehl gibt keine erfolgreiche Hinzufügung zurück.

SUB Main()
    # Übergeben Sie den Namen über eine String-Variable.

    # Übergeben Sie den Namen über eine String-Variable.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Übergeben Sie den Namen über eine String-Variable.

### Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server.

```vb
# Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server.
#
# Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter
# arbeitet auf diesem Client und sendet keine Anfrage an den Server.
#
# `Unit`. Der Befehl gibt keine erfolgreiche Hinzufügung zurück.

SUB Main()
    # Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server.

    # Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
