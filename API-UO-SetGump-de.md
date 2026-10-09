# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert das Feld eines vorhandenen Servers gump.

## Genaue Syntax

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## Parameter

- `gumpId` — Nur Form mit vier Argumenten: serial/id oder Nullindex gump. Formular mit drei Verwendungen -1 – ausgewählter/letzter gump.
- `identifier` — Zeichenfolge "checkbox", "radio" oder "textentry", Groß- und Kleinschreibung spielt keine Rolle. Ein nicht unterstützter Name ändert das Feld nicht.
- `key` — Integer: erstes LocalSerial/ID-Element, dann Nullindex unter den Elementen des angegebenen Typs. Kein Element – ​​Fehlermeldung.
- `stateValue` — Für checkbox/radio: "checked", "true" ohne Berücksichtigung der Groß-/Kleinschreibung oder Nicht-Null-Erkennung. Integer umfasst; der andere schaltet sich aus. Für textentry – sämtlicher Text über ToString.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- SetGumpValue ruft TrySetGumpValue auf; wenn 0 eine Meldung anzeigt. Ändert das lokale Feld eines bereits vorhandenen gump und registriert hook nicht, das auf ein neues Fenster wartet.
- Beim Ändern von checkbox/textentry wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SetGump

Ändert das Feld eines vorhandenen Servers gump.

SetGumpValue ruft TrySetGumpValue auf; wenn 0 eine Meldung anzeigt. Ändert das lokale Feld eines bereits vorhandenen gump und registriert hook nicht, das auf ein neues Fenster wartet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetGump`.

#### 2. SetGumpValue

SetGumpValue ruft TrySetGumpValue auf; wenn 0 eine Meldung anzeigt. Ändert das lokale Feld eines bereits vorhandenen gump und registriert hook nicht, das auf ein neues Fenster wartet.

Beim Ändern von checkbox/textentry wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Beim Ändern von checkbox/textentry wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TrySetGumpValueUnsafe`.

Beim Ändern von checkbox/textentry wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert das Feld eines vorhandenen Servers gump.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert das Feld eines vorhandenen Servers gump.

    # Ändert das Feld eines vorhandenen Servers gump.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert das Feld eines vorhandenen Servers gump.

### Explizite Option

```vb
# Explizite Option
#
# Ändert das Feld eines vorhandenen Servers gump.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # SetGumpValue ruft TrySetGumpValue auf; wenn 0 eine Meldung anzeigt. Ändert bereits das lokale Feld
    # vorhandenes gump und registriert hook nicht und wartet auf ein neues Fenster.

    # SetGumpValue ruft TrySetGumpValue auf; wenn 0 eine Meldung anzeigt. Ändert das lokale Feld eines bereits vorhandenen gump und registriert hook nicht, das auf ein neues Fenster wartet.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- SetGumpValue ruft TrySetGumpValue auf; wenn 0 eine Meldung anzeigt. Ändert das lokale Feld eines bereits vorhandenen gump und registriert hook nicht, das auf ein neues Fenster wartet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert das Feld eines vorhandenen Servers gump.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Beim Ändern von checkbox/textentry wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie
    # Taste über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.

    # Beim Ändern von checkbox/textentry wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Beim Ändern von checkbox/textentry wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
