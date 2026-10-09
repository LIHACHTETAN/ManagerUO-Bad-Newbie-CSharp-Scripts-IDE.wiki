# UO.WaitGumpCheck

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert bis zu drei checkbox-Felder des aktuellen gump.

## Genaue Syntax

```text
UO.WaitGumpCheck(index:Any, state:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any, index3:Any, state3:Any) -> Unit
```

## Parameter

- `index` — Integer ID Element oder Nullindex, wie in SetGump. Die Argumente kommen paarweise vor: selector, value.
- `index2` — Integer ID Element oder Nullindex, wie in SetGump. Die Argumente kommen paarweise vor: selector, value.
- `index3` — Integer ID Element oder Nullindex, wie in SetGump. Die Argumente kommen paarweise vor: selector, value.
- `state` — Feldwert über ToString. Checkbox umfasst "checked"/"true"/Zahlen ungleich Null; textentry akzeptiert den Text.
- `text` — Feldwert über ToString. Checkbox umfasst "checked"/"true"/Zahlen ungleich Null; textentry akzeptiert den Text.
- `state2` — Feldwert über ToString. Checkbox umfasst "checked"/"true"/Zahlen ungleich Null; textentry akzeptiert den Text.
- `text2` — Feldwert über ToString. Checkbox umfasst "checked"/"true"/Zahlen ungleich Null; textentry akzeptiert den Text.
- `state3` — Feldwert über ToString. Checkbox umfasst "checked"/"true"/Zahlen ungleich Null; textentry akzeptiert den Text.
- `text3` — Feldwert über ToString. Checkbox umfasst "checked"/"true"/Zahlen ungleich Null; textentry akzeptiert den Text.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes Argument SetGumpValue(-1, "checkbox", selector, value) auf. Alle registrierten Formulare sind 2-, 4- oder 6-Argumente.
- Der Name Wait bedeutet nicht Warten: Es gibt keine Blockierung und keine Warteschlange für das zukünftige gump. Wenn ein Feld fehlt, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Ändert bis zu drei checkbox-Felder des aktuellen gump.

ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes Argument SetGumpValue(-1, "checkbox", selector, value) auf. Alle registrierten Formulare sind 2-, 4- oder 6-Argumente.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes Argument SetGumpValue(-1, "checkbox", selector, value) auf. Alle registrierten Formulare sind 2-, 4- oder 6-Argumente.

Der Name Wait bedeutet nicht Warten: Es gibt keine Blockierung und keine Warteschlange für das zukünftige gump. Wenn ein Feld fehlt, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Der Name Wait bedeutet nicht Warten: Es gibt keine Blockierung und keine Warteschlange für das zukünftige gump. Wenn ein Feld fehlt, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TrySetGumpValueUnsafe`.

Der Name Wait bedeutet nicht Warten: Es gibt keine Blockierung und keine Warteschlange für das zukünftige gump. Wenn ein Feld fehlt, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert bis zu drei checkbox-Felder des aktuellen gump.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert bis zu drei checkbox-Felder des aktuellen gump.

    # Ändert bis zu drei checkbox-Felder des aktuellen gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert bis zu drei checkbox-Felder des aktuellen gump.

### Explizite Option

```vb
# Explizite Option
#
# Ändert bis zu drei checkbox-Felder des aktuellen gump.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft SetGumpValue(-1,
    # "checkbox", selector, value). Alle registrierten Formulare sind 2-, 4- oder 6-Argumente.

    # ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes Argument SetGumpValue(-1, "checkbox", selector, value) auf. Alle registrierten Formulare sind 2-, 4- oder 6-Argumente.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes Argument SetGumpValue(-1, "checkbox", selector, value) auf. Alle registrierten Formulare sind 2-, 4- oder 6-Argumente.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert bis zu drei checkbox-Felder des aktuellen gump.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der Name Wait bedeutet nicht Warten: Es gibt keine Blockierung und keine Warteschlange für das zukünftige gump. Wann
    # Wenn kein Feld vorhanden ist, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

    # Der Name Wait bedeutet nicht Warten: Es gibt keine Blockierung und keine Warteschlange für das zukünftige gump. Wenn ein Feld fehlt, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0, 2, 1)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Name Wait bedeutet nicht Warten: Es gibt keine Blockierung und keine Warteschlange für das zukünftige gump. Wenn ein Feld fehlt, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

---

[ru](API-UO-WaitGumpCheck) · [en](API-UO-WaitGumpCheck-en) · [uk](API-UO-WaitGumpCheck-uk) · [de](API-UO-WaitGumpCheck-de) · [fr](API-UO-WaitGumpCheck-fr) · [it](API-UO-WaitGumpCheck-it) · [es](API-UO-WaitGumpCheck-es) · [zh-tw](API-UO-WaitGumpCheck-zh-tw) · [ja](API-UO-WaitGumpCheck-ja) · [ko](API-UO-WaitGumpCheck-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
