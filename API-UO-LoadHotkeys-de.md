# UO.LoadHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Lädt gespeicherte Makros und Hotkeys.

## Genaue Syntax

```text
UO.LoadHotkeys() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Lädt gespeicherte Makros und Hotkeys.

LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. LoadHotkeys

LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `LoadHotkeys`.

Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Lädt gespeicherte Makros und Hotkeys.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Lädt gespeicherte Makros und Hotkeys.

    # Lädt gespeicherte Makros und Hotkeys.
    UO.LoadHotkeys()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Lädt gespeicherte Makros und Hotkeys.

### Explizite Option

```vb
# Explizite Option
#
# Lädt gespeicherte Makros und Hotkeys.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird ersetzt
    # lokale Profildaten.

    # LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.
    UO.Print(UO.ProfileName())
    UO.LoadHotkeys()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Lädt gespeicherte Makros und Hotkeys.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Serverbestätigung hiervon
    # es gibt kein Team.

    # Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
    UO.LoadHotkeys()
    UO.Print("Macros loaded")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

---

[ru](API-UO-LoadHotkeys) · [en](API-UO-LoadHotkeys-en) · [uk](API-UO-LoadHotkeys-uk) · [de](API-UO-LoadHotkeys-de) · [fr](API-UO-LoadHotkeys-fr) · [it](API-UO-LoadHotkeys-it) · [es](API-UO-LoadHotkeys-es) · [zh-tw](API-UO-LoadHotkeys-zh-tw) · [ja](API-UO-LoadHotkeys-ja) · [ko](API-UO-LoadHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
