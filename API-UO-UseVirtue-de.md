# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Anwendung der Tugend.

## Genaue Syntax

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## Parameter

- `VirtueName` — Beim Namen honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality wird die Groß-/Kleinschreibung nicht beachtet, Leerzeichen werden entfernt, oder decimal-Text ID 1..8.

## Rückgabewert

Integer Boolean: 1 – gültig ID 1..8 gesendet über Send_InvokeVirtueRequest; 0 – unbekannter Name/ungültiger ID. Dies ist keine Bestätigung des Servereffekts.

## Verhalten

- Die Namen entsprechen ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Diese Funktion verwendet int.TryParse, keine 0x-Konvertierung.
- Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert die Anwendung der Tugend.

Die Namen entsprechen ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Diese Funktion verwendet int.TryParse, keine 0x-Konvertierung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

Die Namen entsprechen ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Diese Funktion verwendet int.TryParse, keine 0x-Konvertierung.

Integer Boolean: 1 – gültig ID 1..8 gesendet über Send_InvokeVirtueRequest; 0 – unbekannter Name/ungültiger ID. Dies ist keine Bestätigung des Servereffekts.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseVirtue`.

Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert die Anwendung der Tugend.
#
# Integer Boolean: 1 – gültig ID 1..8 gesendet über Send_InvokeVirtueRequest; 0 —
# unbekannter Name/ungültiger ID. Dies ist keine Bestätigung des Servereffekts.

Sub Main()
    # Fordert die Anwendung der Tugend.

    # Fordert die Anwendung der Tugend.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert die Anwendung der Tugend.

### Explizite Option

```vb
# Explizite Option
#
# Fordert die Anwendung der Tugend.
#
# Integer Boolean: 1 – gültig ID 1..8 gesendet über Send_InvokeVirtueRequest; 0 —
# unbekannter Name/ungültiger ID. Dies ist keine Bestätigung des Servereffekts.

Sub Main()
    # Die Namen entsprechen ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing Diese Funktion verwendet int.TryParse, nicht
    # 0x-Konvertierung.

    # Die Namen entsprechen ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Diese Funktion verwendet int.TryParse, keine 0x-Konvertierung.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Namen entsprechen ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Diese Funktion verwendet int.TryParse, keine 0x-Konvertierung.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert die Anwendung der Tugend.
#
# Integer Boolean: 1 – gültig ID 1..8 gesendet über Send_InvokeVirtueRequest; 0 —
# unbekannter Name/ungültiger ID. Dies ist keine Bestätigung des Servereffekts.

Sub Main()
    # Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; das ist
    # definiert den Server.

    # Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
