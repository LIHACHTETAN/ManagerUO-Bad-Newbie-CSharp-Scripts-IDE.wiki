# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.

## Genaue Syntax

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## Parameter

- `container` — Optional serial/alias. Der Standardwert ist bridge.LastTarget. Der Befehl prüft nicht auf IsContainer oder Zugehörigkeit.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Dies ist eine reguläre double-click-Anfrage und kein separater Client-Algorithmus für den Snooping-Skill.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.

ExecuteLegacyManualAlias ruft bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Dies ist eine reguläre double-click-Anfrage und kein separater Client-Algorithmus für den Snooping-Skill.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias ruft bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Dies ist eine reguläre double-click-Anfrage und kein separater Client-Algorithmus für den Snooping-Skill.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.

    # Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.
    UO.Snoop()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.

### Explizite Option

```vb
# Explizite Option
#
# Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias ruft bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Das ist normal
    # double-click ist eine Anfrage, kein separater Client-Algorithmus für den Snooping-Skill.

    # ExecuteLegacyManualAlias ruft bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Dies ist eine reguläre double-click-Anfrage und kein separater Client-Algorithmus für den Snooping-Skill.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias ruft bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Dies ist eine reguläre double-click-Anfrage und kein separater Client-Algorithmus für den Snooping-Skill.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
