# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge.

## Genaue Syntax

```text
UO.GetWeaponAbilities() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array positive Integer ID Fähigkeiten der aktuellen Waffe. Das High-Flag 0x80 wird entfernt; Nullwerte sind ausgeschlossen. Ohne Player – ein leeres Array.

## Verhalten

- Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge. Gibt die verfügbaren ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetWeaponAbilities

Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge.

Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge. Gibt die verfügbaren ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge. Gibt die verfügbaren ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.

Array positive Integer ID Fähigkeiten der aktuellen Waffe. Das High-Flag 0x80 wird entfernt; Nullwerte sind ausgeschlossen. Ohne Player – ein leeres Array.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWeaponAbilities`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in
# Originalbestellung.
#
# Array positive Integer ID Fähigkeiten der aktuellen Waffe. Das High-Flag 0x80 wird entfernt; null
# Werte ausgeschlossen. Ohne Player – ein leeres Array.

Sub Main()
    # Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in
    # Originalbestellung.

    # Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge.

### Explizite Option

```vb
# Explizite Option
#
# Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in
# Originalbestellung.
#
# Array positive Integer ID Fähigkeiten der aktuellen Waffe. Das High-Flag 0x80 wird entfernt; null
# Werte ausgeschlossen. Ohne Player – ein leeres Array.

Sub Main()
    # Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in
    # Originalbestellung. Gibt die verfügbaren ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.

    # Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge. Gibt die verfügbaren ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in der ursprünglichen Reihenfolge. Gibt die verfügbaren ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Bridge liest Player.Abilities, wendet ((byte)value & 0x7F) an und speichert positives ID in
# Originalbestellung.
#
# Array positive Integer ID Fähigkeiten der aktuellen Waffe. Das High-Flag 0x80 wird entfernt; null
# Werte ausgeschlossen. Ohne Player – ein leeres Array.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
