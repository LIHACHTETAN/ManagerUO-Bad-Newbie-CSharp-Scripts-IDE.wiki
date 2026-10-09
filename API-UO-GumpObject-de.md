# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.

## Genaue Syntax

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## Parameter

- `id` — Integer: Entspricht zuerst LocalSerial oder ServerSerial, dann dem Nullindex in der aktuellen Liste gumps. Dies sind keine ID-Tasten.
- `gumpId` — Integer: Entspricht zuerst LocalSerial oder ServerSerial, dann dem Nullindex in der aktuellen Liste gumps. Dies sind keine ID-Tasten.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte gump wird zu null und eine Meldung wird angezeigt.
- Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Verwenden Sie für die stable-Auswahl den aktuellen serial/id.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.

Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte gump wird zu null und eine Meldung wird angezeigt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte gump wird zu null und eine Meldung wird angezeigt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SelectGump`.

Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Verwenden Sie für die stable-Auswahl den aktuellen serial/id.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.

    # Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.

### Explizite Option

```vb
# Explizite Option
#
# Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index übernommen
    # 0..count-1. Nicht gefunden – das ausgewählte gump wird zu null und eine Meldung wird angezeigt.

    # Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte gump wird zu null und eine Meldung wird angezeigt.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte gump wird zu null und eine Meldung wird angezeigt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Wählt einen vorhandenen Server gump für nachfolgende Aufrufe aus.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Die Indizes ändern sich beim Öffnen/Schließen
    # Fenster; Verwenden Sie für die stable-Auswahl den aktuellen serial/id.

    # Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Verwenden Sie für die stable-Auswahl den aktuellen serial/id.
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Verwenden Sie für die stable-Auswahl den aktuellen serial/id.

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
