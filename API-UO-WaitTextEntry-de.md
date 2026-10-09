# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Versucht, Text in textentry des aktuellen gump zu schreiben.

## Genaue Syntax

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## Parameter

- `Value` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteClientApiCompatibility ruft SetGumpValue(-1, "textentry", -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Das Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der gump-Implementierung zugeordnet ist.
- Der zukünftige gump wartet nicht, öffnet prompt nicht und registriert hook nicht. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Versucht, Text in textentry des aktuellen gump zu schreiben.

ExecuteClientApiCompatibility ruft SetGumpValue(-1, "textentry", -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Das Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der gump-Implementierung zugeordnet ist.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility ruft SetGumpValue(-1, "textentry", -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Das Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der gump-Implementierung zugeordnet ist.

Der zukünftige gump wartet nicht, öffnet prompt nicht und registriert hook nicht. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Der zukünftige gump wartet nicht, öffnet prompt nicht und registriert hook nicht. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TrySetGumpValueUnsafe`.

Der zukünftige gump wartet nicht, öffnet prompt nicht und registriert hook nicht. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Versucht, Text in textentry des aktuellen gump zu schreiben.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Versucht, Text in textentry des aktuellen gump zu schreiben.

    # Versucht, Text in textentry des aktuellen gump zu schreiben.
    UO.WaitTextEntry("Example")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Versucht, Text in textentry des aktuellen gump zu schreiben.

### Explizite Option

```vb
# Explizite Option
#
# Versucht, Text in textentry des aktuellen gump zu schreiben.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteClientApiCompatibility ruft SetGumpValue(-1, "textentry", -1, Text(0)) auf. key=-1 nicht
    # ist ein normaler Nullindex: Schreiben ist nur möglich, wenn das Feld vorhanden ist
    # wird solchen ID in der gump-Implementierung zugeordnet.

    # ExecuteClientApiCompatibility ruft SetGumpValue(-1, "textentry", -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Das Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der gump-Implementierung zugeordnet ist.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility ruft SetGumpValue(-1, "textentry", -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Das Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der gump-Implementierung zugeordnet ist.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Versucht, Text in textentry des aktuellen gump zu schreiben.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der zukünftige gump wartet nicht, öffnet prompt nicht und registriert hook nicht. Wenn kein passendes Feld vorhanden ist,
    # SetGumpValue zeigt eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

    # Der zukünftige gump wartet nicht, öffnet prompt nicht und registriert hook nicht. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der zukünftige gump wartet nicht, öffnet prompt nicht und registriert hook nicht. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
