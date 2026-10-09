# UO.ClientPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.

## Genaue Syntax

```text
UO.ClientPath() -> String
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Pfad zum Verzeichnis. Dies ist nicht Boolean, kein Array und nicht ID. Ein leerer Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen Standardarbeitsordner.

## Verhalten

- Liest CUOEnviroment.ExecutablePath. Dabei handelt es sich nicht um eine Fahrtroute, eine Liste von Wegpunkten, einen Skriptordner oder einen Pfad zu Spieldaten.
- Der Befehl liest nur den Pfad, öffnet, erstellt oder speichert nichts. Das nachgestellte Trennzeichen sollte nicht angenommen werden; Beispiel helper fügt es bei Bedarf hinzu.
- Der Name des Spiels/Clients ist API und wird mit UO geschrieben. ClientPath gibt das Client-Verzeichnis zurück, ClientProfilePath gibt das aktive Profilverzeichnis zurück.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Wählt den Zweig ClientPath aus und liest bridge.ClientPath.

Umschließt den Pfad in InjectionValue mit dem Wert String; Es liegt keine Netzwerkanfrage vor.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Liest CUOEnviroment.ExecutablePath. Dabei handelt es sich nicht um eine Fahrtroute, eine Liste von Wegpunkten, einen Skriptordner oder einen Pfad zu Spieldaten.


## Beispiele

### Lesen Sie den Pfad

```vb
# Lesen Sie den Pfad
#
# Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.
#
# String – Pfad zum Verzeichnis. Dies ist nicht Boolean, kein Array und nicht ID. Ein leerer
# Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen
# Standardarbeitsordner.

SUB Main()
    # Es gibt keine Argumente. folder – Zeichenfolge; ein leerer Wert wird separat verarbeitet.

    # Es gibt keine Argumente. folder – Zeichenfolge; ein leerer Wert wird separat verarbeitet.
    VAR folder = UO.ClientPath()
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
# Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.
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
# Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.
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

    VAR folder = UO.ClientPath()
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

[ru](API-UO-ClientPath) · [en](API-UO-ClientPath-en) · [uk](API-UO-ClientPath-uk) · [de](API-UO-ClientPath-de) · [fr](API-UO-ClientPath-fr) · [it](API-UO-ClientPath-it) · [es](API-UO-ClientPath-es) · [zh-tw](API-UO-ClientPath-zh-tw) · [ja](API-UO-ClientPath-ja) · [ko](API-UO-ClientPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
