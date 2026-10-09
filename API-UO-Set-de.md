# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert eine von drei legacy-Einstellungen.

## Genaue Syntax

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## Parameter

- `name` — Zeichenfolge ohne Berücksichtigung der Groß- und Kleinschreibung: "finddistance", "grabdelay" oder "equipfordress". Der unbekannte Name wird stillschweigend ignoriert.
- `value` — Integer oder decimal/0x-Text. Für die Zeichenfolgenform TryStr2Int; Ungültiger Text wird zu 0, kein Fehler.
- `valueStr` — Integer oder decimal/0x-Text. Für die Zeichenfolgenform TryStr2Int; Ungültiger Text wird zu 0, kein Fehler.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- finddistance ruft bridge.SetFindDistance auf, grabdelay ruft bridge.SetGrabDelay auf, equipfordress weist state.UseEquipForDress zu. Dies sind drei separate Einstellungen; Es gibt keine universellen, willkürlichen setter-Eigenschaften.
- Der String-Wert wird zunächst von TryStr2Int in fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Set

Ändert eine von drei legacy-Einstellungen.

finddistance ruft bridge.SetFindDistance auf, grabdelay ruft bridge.SetGrabDelay auf, equipfordress weist state.UseEquipForDress zu. Dies sind drei separate Einstellungen; Es gibt keine universellen, willkürlichen setter-Eigenschaften.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Set`.

#### 2. SetFindDistance

finddistance ruft bridge.SetFindDistance auf, grabdelay ruft bridge.SetGrabDelay auf, equipfordress weist state.UseEquipForDress zu. Dies sind drei separate Einstellungen; Es gibt keine universellen, willkürlichen setter-Eigenschaften.

Der String-Wert wird zunächst von TryStr2Int in fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetFindDistance`.

#### 3. SetGrabDelay

Der String-Wert wird zunächst von TryStr2Int in fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetGrabDelay`.

Der String-Wert wird zunächst von TryStr2Int in fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert eine von drei legacy-Einstellungen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert eine von drei legacy-Einstellungen.

    # Ändert eine von drei legacy-Einstellungen.
    UO.Set("finddistance", 10)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert eine von drei legacy-Einstellungen.

### Explizite Option

```vb
# Explizite Option
#
# Ändert eine von drei legacy-Einstellungen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # finddistance ruft bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress auf
    # weist state.UseEquipForDress zu. Dies sind drei separate Einstellungen; universal setter
    # es gibt keine willkürlichen Eigenschaften.

    # finddistance ruft bridge.SetFindDistance auf, grabdelay ruft bridge.SetGrabDelay auf, equipfordress weist state.UseEquipForDress zu. Dies sind drei separate Einstellungen; Es gibt keine universellen, willkürlichen setter-Eigenschaften.
    UO.Set("grabdelay", "250")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- finddistance ruft bridge.SetFindDistance auf, grabdelay ruft bridge.SetGrabDelay auf, equipfordress weist state.UseEquipForDress zu. Dies sind drei separate Einstellungen; Es gibt keine universellen, willkürlichen setter-Eigenschaften.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert eine von drei legacy-Einstellungen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der String-Wert wird zunächst von TryStr2Int in fallback=0 konvertiert. Daher kann ein Tippfehler vorliegen
    # Schreiben Sie 0 in die erkannte Einstellung. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

    # Der String-Wert wird zunächst von TryStr2Int in fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der String-Wert wird zunächst von TryStr2Int in fallback=0 konvertiert. Daher könnte ein Tippfehler dazu führen, dass 0 in die erkannte Einstellung geschrieben wird. Set selbst sucht nicht nach Gegenständen und zieht sich nicht um.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
