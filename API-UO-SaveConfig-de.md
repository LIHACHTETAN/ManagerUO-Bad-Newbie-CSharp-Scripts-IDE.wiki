# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert das aktuelle Profil ClassicUO.

## Genaue Syntax

```text
UO.SaveConfig() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SaveConfig

Speichert das aktuelle Profil ClassicUO.

SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SaveConfig`.

#### 2. SaveConfig

SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SaveConfig`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Speichert das aktuelle Profil ClassicUO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Speichert das aktuelle Profil ClassicUO.

    # Speichert das aktuelle Profil ClassicUO.
    UO.SaveConfig()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert das aktuelle Profil ClassicUO.

### Explizite Option

```vb
# Explizite Option
#
# Speichert das aktuelle Profil ClassicUO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt
    # lokale Profileinstellungen; Der Pfad wird von ProfileManager übernommen.

    # SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- SaveConfig ruft ProfileManager.SaveCurrentProfile über Invoke auf. Der Befehl schreibt die lokalen Profileinstellungen; Der Pfad wird von ProfileManager übernommen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Speichert das aktuelle Profil ClassicUO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
