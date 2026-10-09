# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert das lokale Flag SilentMode runtime.

## Genaue Syntax

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## Parameter

- `Value` — 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Ändert das lokale Flag SilentMode runtime.

Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GumpLinesResult`.

Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.


## Beispiele

### Direkter Anruf

```vb

Sub Main()
    # Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere
    # Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im
    # Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene
    # Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

    UO.SetSilentMode(1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

### Explizite Option

```vb

Sub Main()
    # Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere
    # Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im
    # Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene
    # Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

    UO.SetSilentMode(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

### Vollständige Hilfsfunktion

```vb

Sub Main()
    # Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere
    # Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im
    # Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene
    # Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: Bei 0 werden nichtleere Ergebnisse von GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich im Textfenster angezeigt und dieses geöffnet; bei 1 entfällt diese Anzeige. Das zurückgegebene Array bleibt unverändert. Andere Print-Aufrufe, Töne und Servermeldungen sind nicht betroffen.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
