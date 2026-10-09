# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Aktiviert oder deaktiviert die automatische Wiederverbindung.

## Genaue Syntax

```text
UO.SetARStatus(Value:Any) -> Unit
```

## Parameter

- `Value` — 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.SetAutoReconnect ändert die Einstellung für die automatische Wiederverbindung. Der Wert wird als enabled != 0 interpretiert; Es erfolgt keine unmittelbare Anmeldung/Abmeldung am Server.
- Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Aktiviert oder deaktiviert die automatische Wiederverbindung.

Bridge.SetAutoReconnect ändert die Einstellung für die automatische Wiederverbindung. Der Wert wird als enabled != 0 interpretiert; Es erfolgt keine unmittelbare Anmeldung/Abmeldung am Server.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect ändert die Einstellung für die automatische Wiederverbindung. Der Wert wird als enabled != 0 interpretiert; Es erfolgt keine unmittelbare Anmeldung/Abmeldung am Server.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetAutoReconnect`.

Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Aktiviert oder deaktiviert die automatische Wiederverbindung.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Aktiviert oder deaktiviert die automatische Wiederverbindung.

    # Aktiviert oder deaktiviert die automatische Wiederverbindung.
    UO.SetARStatus(1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Aktiviert oder deaktiviert die automatische Wiederverbindung.

### Explizite Option

```vb
# Explizite Option
#
# Aktiviert oder deaktiviert die automatische Wiederverbindung.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.SetAutoReconnect ändert die Einstellung für die automatische Wiederverbindung. Die Bedeutung wird interpretiert
    # als enabled != 0; Es erfolgt keine unmittelbare Anmeldung/Abmeldung am Server.

    # Bridge.SetAutoReconnect ändert die Einstellung für die automatische Wiederverbindung. Der Wert wird als enabled != 0 interpretiert; Es erfolgt keine unmittelbare Anmeldung/Abmeldung am Server.
    UO.SetARStatus(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.SetAutoReconnect ändert die Einstellung für die automatische Wiederverbindung. Der Wert wird als enabled != 0 interpretiert; Es erfolgt keine unmittelbare Anmeldung/Abmeldung am Server.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Aktiviert oder deaktiviert die automatische Wiederverbindung.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und ist es auch nicht
    # bestätigt die Verarbeitung durch den Server.

    # Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode wird als separates Argument übergeben
    UO.SetARStatus(mode)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
