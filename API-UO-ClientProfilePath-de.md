# UO.ClientProfilePath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt das aktuelle Clientprofilverzeichnis zurück.

## Genaue Syntax

```text
UO.ClientProfilePath() -> String
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Pfad zum Verzeichnis. Dies ist nicht Boolean, kein Array und nicht ID. Ein leerer Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen Standardarbeitsordner.

## Verhalten

- Lesen Sie ProfileManager.ProfilePath; Wenn das Profil noch nicht ausgewählt wurde, wird ein leerer String zurückgegeben. Der Anruf selbst erstellt kein Profil und überträgt keine Einstellungen.
- Der Befehl liest nur den Pfad, öffnet, erstellt oder speichert nichts. Das nachgestellte Trennzeichen sollte nicht angenommen werden; Beispiel helper fügt es bei Bedarf hinzu.
- Der Name des Spiels/Clients ist API und wird mit UO geschrieben. ClientPath gibt das Client-Verzeichnis zurück, ClientProfilePath gibt das aktive Profilverzeichnis zurück.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Wählt den Zweig ClientProfilePath aus und liest bridge.CurrentProfilePath.

Umschließt den Pfad in InjectionValue mit dem Wert String; Es liegt keine Netzwerkanfrage vor.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Lesen Sie ProfileManager.ProfilePath; Wenn das Profil noch nicht ausgewählt wurde, wird ein leerer String zurückgegeben. Der Anruf selbst erstellt kein Profil und überträgt keine Einstellungen.


## Beispiele

### Lesen Sie den Pfad

```vb
# Lesen Sie den Pfad
#
# Gibt das aktuelle Clientprofilverzeichnis zurück.
#
# String – Pfad zum Verzeichnis. Dies ist nicht Boolean, kein Array und nicht ID. Ein leerer
# Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen
# Standardarbeitsordner.

SUB Main()
    # Es gibt keine Argumente. folder – Zeichenfolge; ein leerer Wert wird separat verarbeitet.

    # Es gibt keine Argumente. folder – Zeichenfolge; ein leerer Wert wird separat verarbeitet.
    VAR folder = UO.ClientProfilePath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente. folder – Zeichenfolge; ein leerer Wert wird separat verarbeitet.

### Vergleichen Sie den Kundenordner mit dem Profilordner

```vb
# Vergleichen Sie den Kundenordner mit dem Profilordner
#
# Gibt das aktuelle Clientprofilverzeichnis zurück.
#
# String – Pfad zum Verzeichnis. Dies ist nicht Boolean, kein Array und nicht ID. Ein leerer
# Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen
# Standardarbeitsordner.

SUB Main()
    # Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die
    # Konfiguration oder das Profil zu ändern.

    # Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die Konfiguration oder das Profil zu ändern.
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die Konfiguration oder das Profil zu ändern.

### Vollständige Funktion zum Erstellen des Pfads zu Ihrer Datei

```vb
# Vollständige Funktion zum Erstellen des Pfads zu Ihrer Datei
#
# Gibt das aktuelle Clientprofilverzeichnis zurück.
#
# String – Pfad zum Verzeichnis. Dies ist nicht Boolean, kein Array und nicht ID. Ein leerer
# Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen
# Standardarbeitsordner.

SUB Main()
    # ChildPath wird vollständig angezeigt: folder ist das resultierende Verzeichnis, leaf ist der
    # Dateiname. Dies ist eine Zeichenfolgenverkettung für einen bestimmten Namen, kein universeller
    # Pfadnormalisierer.
    # Die Datei wird nicht erstellt oder gelesen; Zuerst können Sie die resultierende Zeichenfolge
    # überprüfen.

    VAR folder = UO.ClientProfilePath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # Nur der Name Ihrer eigenen Datei, zum Beispiel sample.json.
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- ChildPath wird vollständig angezeigt: folder ist das resultierende Verzeichnis, leaf ist der Dateiname. Dies ist eine Zeichenfolgenverkettung für einen bestimmten Namen, kein universeller Pfadnormalisierer.
- Die Datei wird nicht erstellt oder gelesen; Zuerst können Sie die resultierende Zeichenfolge überprüfen.

---

[ru](API-UO-ClientProfilePath) · [en](API-UO-ClientProfilePath-en) · [uk](API-UO-ClientProfilePath-uk) · [de](API-UO-ClientProfilePath-de) · [fr](API-UO-ClientProfilePath-fr) · [it](API-UO-ClientProfilePath-it) · [es](API-UO-ClientProfilePath-es) · [zh-tw](API-UO-ClientProfilePath-zh-tw) · [ja](API-UO-ClientProfilePath-ja) · [ko](API-UO-ClientProfilePath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
