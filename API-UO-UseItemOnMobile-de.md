# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

## Genaue Syntax

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## Parameter

- `ItemSerial` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `TargetSerial` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteClientApiCompatibility ruft zuerst bridge.WaitTargetObject(TargetSerial) auf, dann bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten bridge-Aufrufe aktualisieren runtime TicksTarget/TicksUse nicht.
- Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes target übersehen wird, aber der Server bestimmt trotzdem die Gültigkeit der Aktion.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

ExecuteClientApiCompatibility ruft zuerst bridge.WaitTargetObject(TargetSerial) auf, dann bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten bridge-Aufrufe aktualisieren runtime TicksTarget/TicksUse nicht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility ruft zuerst bridge.WaitTargetObject(TargetSerial) auf, dann bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten bridge-Aufrufe aktualisieren runtime TicksTarget/TicksUse nicht.

Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes target übersehen wird, aber der Server bestimmt trotzdem die Gültigkeit der Aktion.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

#### 3. UseObject

Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes target übersehen wird, aber der Server bestimmt trotzdem die Gültigkeit der Aktion.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes target übersehen wird, aber der Server bestimmt trotzdem die Gültigkeit der Aktion.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

    # Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

### Explizite Option

```vb
# Explizite Option
#
# Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteClientApiCompatibility ruft dann zuerst bridge.WaitTargetObject(TargetSerial) auf
    # bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten bridge-Aufrufe sind es nicht
    # Aktualisieren Sie runtime TicksTarget/TicksUse.

    # ExecuteClientApiCompatibility ruft zuerst bridge.WaitTargetObject(TargetSerial) auf, dann bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten bridge-Aufrufe aktualisieren runtime TicksTarget/TicksUse nicht.
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility ruft zuerst bridge.WaitTargetObject(TargetSerial) auf, dann bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten bridge-Aufrufe aktualisieren runtime TicksTarget/TicksUse nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf cursor. Vorbereiten des Ziels vor der Verwendung
    # verhindert die Weitergabe eines schnell eingetroffenen target, der Server bestimmt aber dennoch die Gültigkeit
    # Aktionen.

    # Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes target übersehen wird, aber der Server bestimmt trotzdem die Gültigkeit der Aktion.
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes target übersehen wird, aber der Server bestimmt trotzdem die Gültigkeit der Aktion.

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
