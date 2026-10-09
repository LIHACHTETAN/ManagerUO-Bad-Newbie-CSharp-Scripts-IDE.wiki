# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

## Genaue Syntax

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## Parameter

- `Value` — 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyCanLoot legt Party.CanLoot lokal fest und ruft RequestPartyLootState(enabled) auf. Value ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server prüft weiterhin die Regeln.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

PartyCanLoot legt Party.CanLoot lokal fest und ruft RequestPartyLootState(enabled) auf. Value ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server prüft weiterhin die Regeln.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot legt Party.CanLoot lokal fest und ruft RequestPartyLootState(enabled) auf. Value ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server prüft weiterhin die Regeln.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartyCanLoot`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

    # Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.
    UO.PartyCanLootMe(1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

### Explizite Option

```vb
# Explizite Option
#
# Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # PartyCanLoot legt Party.CanLoot lokal fest und ruft RequestPartyLootState(enabled) auf.
    # Value ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server prüft weiterhin die Regeln.

    # PartyCanLoot legt Party.CanLoot lokal fest und ruft RequestPartyLootState(enabled) auf. Value ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server prüft weiterhin die Regeln.
    UO.PartyCanLootMe(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PartyCanLoot legt Party.CanLoot lokal fest und ruft RequestPartyLootState(enabled) auf. Value ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server prüft weiterhin die Regeln.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode wird als separates Argument übergeben
    UO.PartyCanLootMe(mode)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
