# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Aktiviert oder deaktiviert den Client-Sprachfilter.

## Genaue Syntax

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
```

## Parameter

- `enabled` — Optionaler Wert: ohne Argument ist der Filter aktiviert; 0 schaltet sich aus, Integer ungleich Null schaltet ein.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Schreibt das normalisierte Flag in runtime state und übergibt es an den Manager. Der Filter beeinflusst die Verarbeitung des Clients; Serverereignisse und andere Protokolleinstellungen bleiben getrennt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Aktiviert oder deaktiviert den Client-Sprachfilter. Zu diesem Zeitpunkt werden `SetSpeechFilter` aufgerufen. Der Status von `SpeechFilter` wird gelesen oder geändert. Schreibt das normalisierte Flag in runtime state und übergibt es an den Manager. Der Filter beeinflusst die Verarbeitung des Clients; Serverereignisse und andere Protokolleinstellungen bleiben getrennt.

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

Die `SetSpeechFilter`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `SetSpeechFilter` aufgerufen.

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetSpeechFilter`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Ohne Argument aktivieren

```vb
# Ohne Argument aktivieren
#
# Aktiviert oder deaktiviert den Client-Sprachfilter.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

    # Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.
    UO.FilterSpeech()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

### Ausschalten

```vb
# Ausschalten
#
# Aktiviert oder deaktiviert den Client-Sprachfilter.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Explizit 0 schaltet den Clientfilter aus.

    # Explizit 0 schaltet den Clientfilter aus.
    UO.FilterSpeech(0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Explizit 0 schaltet den Clientfilter aus.

### Einschalten und dann ausschalten

```vb
# Einschalten und dann ausschalten
#
# Aktiviert oder deaktiviert den Client-Sprachfilter.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

    # Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
