# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert das lokale Flag showZ runtime.

## Genaue Syntax

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## Parameter

- `stateValue` — 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ändert die Koordinaten nicht und sendet das Paket nicht.
- Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SetShowZ

Ändert das lokale Flag showZ runtime.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetShowZ`.

Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert das lokale Flag showZ runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert das lokale Flag showZ runtime.

    # Ändert das lokale Flag showZ runtime.
    UO.SetShowZ(1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert das lokale Flag showZ runtime.

### Explizite Option

```vb
# Explizite Option
#
# Ändert das lokale Flag showZ runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ist es nicht
    # ändert die Koordinaten und sendet das Paket nicht.

    # Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ändert die Koordinaten nicht und sendet das Paket nicht.
    UO.SetShowZ(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ändert die Koordinaten nicht und sendet das Paket nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert das lokale Flag showZ runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Dies ist der compatibility-Speicher des aktuellen runtime. Im Projekt private gibt es keine Verbraucher
    # mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.

    # Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value wird ohne Wimmelbildsuche übertragen
    UO.SetShowZ(value)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
