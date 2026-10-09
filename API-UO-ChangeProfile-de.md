# UO.ChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung getrennt wird.

## Genaue Syntax

```text
UO.ChangeProfile(Name:Any) -> Any
```

## Parameter

- `ProfileName` — Der Name des gespeicherten Profils/Charakters, aufgelöst von TryResolveProfileCharacter für den ausgewählten shard. Ein leerer/unbekannter Name ergibt -4.
- `Name` — Der Name des gespeicherten Profils/Charakters, aufgelöst von TryResolveProfileCharacter für den ausgewählten shard. Ein leerer/unbekannter Name ergibt -4.

## Rückgabewert

Integer: 0 – die Auswahl ist vorbereitet; -2 – Managersitzung oder Verbindung/Spielwelt ist aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/shard ist nicht zulässig.

## Verhalten

- ChangeProfile überträgt leer shard/character; ExtChangeProfile ermöglicht explizites shard und character. In der Manager-Sitzung müssen Sie eine andere Sitzung in ClassicUO Manager auswählen – die laufende Sitzung speichert ihr Profil.
- Bei Erfolg wird das aktuelle Profil gespeichert und entladen, LastServerName geändert, die Einstellungen gespeichert und das nächste character zugewiesen. Die Verbindung selbst startet nicht; Connect wird dafür separat aufgerufen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung getrennt wird. Zu diesem Zeitpunkt werden `ChangeProfileSelection` aufgerufen. ChangeProfile überträgt leer shard/character; ExtChangeProfile ermöglicht explizites shard und character. In der Manager-Sitzung müssen Sie eine andere Sitzung in ClassicUO Manager auswählen – die laufende Sitzung speichert ihr Profil. Bei Erfolg wird das aktuelle Profil gespeichert und entladen, LastServerName geändert, die Einstellungen gespeichert und das nächste character zugewiesen. Die Verbindung selbst startet nicht; Connect wird dafür separat aufgerufen.

```csharp
case "changeprofile":
                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

Die `ChangeProfileSelection`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>
        {
            if (_world.SessionControl != null)
            {
                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");
                return -2;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)
                return -2;
            if (_manager.RunningScriptCount > 1)
                return -3;
            if (string.IsNullOrWhiteSpace(profileName))
                return -4;

            string targetShard = !string.IsNullOrWhiteSpace(shardName)
                ? shardName.Trim()
                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)
                    ? ProfileManager.CurrentProfile.ServerName
                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"
                        ? _world.ServerName
                        : Settings.GlobalSettings.LastServerName;
            if (string.IsNullOrWhiteSpace(targetShard))
                return -4;

            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))
                return -4;

            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)
                ? characterName.Trim()
                : storedCharacter;

            ProfileManager.SaveCurrentProfile();
            ProfileManager.UnLoadProfile();
            Settings.GlobalSettings.LastServerName = targetShard;
            Settings.GlobalSettings.Save();
            if (!string.IsNullOrWhiteSpace(targetCharacter))
                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);
            return 0;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ChangeProfileSelection`.

Ergebnis des externen Befehls: Integer: 0 – die Auswahl ist vorbereitet; -2 – Managersitzung oder Verbindung/Spielwelt ist aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/shard ist nicht zulässig.


## Beispiele

### Fehlercode prüfen

```vb
# Fehlercode prüfen
#
# Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung
# getrennt wird.
#
# Integer: 0 – die Auswahl ist vorbereitet; -2 – Managersitzung oder Verbindung/Spielwelt ist
# aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/shard ist nicht zulässig.

SUB Main()
    # Verwenden Sie den tatsächlich gespeicherten Profilnamen. Ein negativer Code beschreibt einen
    # Fehler.

    # Verwenden Sie den tatsächlich gespeicherten Profilnamen. Ein negativer Code beschreibt einen Fehler.
    VAR status = UO.ChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Verwenden Sie den tatsächlich gespeicherten Profilnamen. Ein negativer Code beschreibt einen Fehler.

### Leerer Name

```vb
# Leerer Name
#
# Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung
# getrennt wird.
#
# Integer: 0 – die Auswahl ist vorbereitet; -2 – Managersitzung oder Verbindung/Spielwelt ist
# aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/shard ist nicht zulässig.

SUB Main()
    # Ein deaktivierter standalone-Client ohne andere Verletzung gibt -4 für einen leeren Namen
    # zurück.

    # Ein deaktivierter standalone-Client ohne andere Verletzung gibt -4 für einen leeren Namen zurück.
    VAR status = UO.ChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein deaktivierter standalone-Client ohne andere Verletzung gibt -4 für einen leeren Namen zurück.

### Verbindung nach erfolgreicher Auswahl

```vb
# Verbindung nach erfolgreicher Auswahl
#
# Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung
# getrennt wird.
#
# Integer: 0 – die Auswahl ist vorbereitet; -2 – Managersitzung oder Verbindung/Spielwelt ist
# aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/shard ist nicht zulässig.

SUB Main()
    # Connect wird erst nach dem Code 0 aufgerufen; Die Serverantwort wurde noch nicht bestätigt.

    # Connect wird erst nach dem Code 0 aufgerufen; Die Serverantwort wurde noch nicht bestätigt.
    VAR status = UO.ChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Connect wird erst nach dem Code 0 aufgerufen; Die Serverantwort wurde noch nicht bestätigt.

---

[ru](API-UO-ChangeProfile) · [en](API-UO-ChangeProfile-en) · [uk](API-UO-ChangeProfile-uk) · [de](API-UO-ChangeProfile-de) · [fr](API-UO-ChangeProfile-fr) · [it](API-UO-ChangeProfile-it) · [es](API-UO-ChangeProfile-es) · [zh-tw](API-UO-ChangeProfile-zh-tw) · [ja](API-UO-ChangeProfile-ja) · [ko](API-UO-ChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
