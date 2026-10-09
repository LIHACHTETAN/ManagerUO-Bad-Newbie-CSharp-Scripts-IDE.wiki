# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Aktiviert oder deaktiviert den Client-Wetterfilter.

## Genaue Syntax

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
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

Aktiviert oder deaktiviert den Client-Wetterfilter. Zu diesem Zeitpunkt werden `SetWeatherFilter` aufgerufen. Der Status von `WeatherFilter` wird gelesen oder geändert. Schreibt das normalisierte Flag in runtime state und übergibt es an den Manager. Der Filter beeinflusst die Verarbeitung des Clients; Serverereignisse und andere Protokolleinstellungen bleiben getrennt.

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

Die `SetWeatherFilter`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `SetWeatherFilter` aufgerufen.

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetWeatherFilter`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Ohne Argument aktivieren

```vb
# Ohne Argument aktivieren
#
# Aktiviert oder deaktiviert den Client-Wetterfilter.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

    # Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.
    UO.FilterWeather()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

### Ausschalten

```vb
# Ausschalten
#
# Aktiviert oder deaktiviert den Client-Wetterfilter.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Explizit 0 schaltet den Clientfilter aus.

    # Explizit 0 schaltet den Clientfilter aus.
    UO.FilterWeather(0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Explizit 0 schaltet den Clientfilter aus.

### Einschalten und dann ausschalten

```vb
# Einschalten und dann ausschalten
#
# Aktiviert oder deaktiviert den Client-Wetterfilter.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

    # Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
