# UO.ApiParameterExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft einen intrinsischen Wert oder Objektselektor.

## Genaue Syntax

```text
UO.ApiParameterExists(name:String) -> Integer
```

## Parameter

- `name` — Erforderlicher String: exakter registrierter Name, kein Aufrufausdruck. Großschreibung und äußere Leerzeichen egal; UO. wird nicht ergänzt. Leer/unbekannt ergibt 0. Eigene Prozeduren zählen nicht.

## Rückgabewert

Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

## Verhalten

- Groß-/Kleinschreibung ist egal. InjectionApi registriert Basic ohne Präfix, InjectionApiUO das Spiel mit UO. Alte Kurzaufrufe erzeugen SC005 mit UO.-Vorschlag; kein stiller Ersatz wird ausgeführt. Attributwerte benötigen ebenfalls UO. ApiNameExists, ApiSignatureExists und ApiParameterExists entfernen äußere Leerzeichen und prüfen den exakten registrierten Namen ohne Präfixergänzung. Sie lesen Metadaten, keinen Serverzustand. Der VB.NET-Reflexionsoperator GetType(TypeName) fehlt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ApiParameterExists

Prüft, ob der Wert runtime oder ein benanntes Objekt registriert ist. Die Groß-/Kleinschreibung von Namen ist nicht wichtig. InjectionApi registriert die Basic-Bibliothek ohne Präfix, InjectionApiUO registriert Spielaufrufe mit UO. Beim alten Kurzaufruf gibt der Analysator SC005 aus und schlägt den registrierten Ersatz UO vor.; Es gibt keine versteckte Ausführung des alten Aufrufs. Charakterstatistikwerte erfordern ebenfalls UO. ApiNameExists, ApiSignatureExists und ApiParameterExists entfernen Leerzeichen an den Rändern und überprüfen den genauen registrierten Namen, ohne ein Präfix hinzuzufügen. Dies ist eine Überprüfung der Metadaten, nicht des Serverstatus. Der Reflexionsoperator VB.NET GetType(TypeName) ist in der Engine nicht implementiert.

```csharp
public int ApiParameterExists(string name)
        {
            string value = (name ?? string.Empty).Trim();
            if (value.Length == 0)
                return 0;

            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))
                return 1;

            return metadata.IntrinsicVariableExists(value) ? 1 : 0;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ApiParameterExists`.

Ergebnis des externen Befehls: Integer 1 falls Registrierung vorhanden, sonst 0. Vergleiche mit TRUE/FALSE oder 1/0 sind akzeptabel. Das Ergebnis bestätigt nicht die Existenz des Spielobjekts, den Erfolg der Aktion oder die Auflösung des Servers.


## Beispiele

### UO.ApiParameterExists — 1

```vb
# UO.ApiParameterExists — 1
#
# Prüft einen intrinsischen Wert oder Objektselektor.
#
# Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine
# Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

SUB Main()
    # Beispiel 1 prüft einen expliziten UO.-Spielnamen und liefert 1. Name und gegebenenfalls
    # Argumentanzahl stehen im Aufruf.

    RETURN UO.ApiParameterExists('UO.GetHP')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 1 prüft einen expliziten UO.-Spielnamen und liefert 1. Name und gegebenenfalls Argumentanzahl stehen im Aufruf.

### UO.ApiParameterExists — 2

```vb
# UO.ApiParameterExists — 2
#
# Prüft einen intrinsischen Wert oder Objektselektor.
#
# Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine
# Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

SUB Main()
    # Beispiel 2 prüft Basic oder einen Selektor: Int(value) existiert, Int() nicht; backpack ist
    # ein Selektor. Ergebnis 1 oder "1:0" entsprechend den Aufrufen.

    VAR name = 'backpack'
    RETURN UO.ApiParameterExists(name)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 2 prüft Basic oder einen Selektor: Int(value) existiert, Int() nicht; backpack ist ein Selektor. Ergebnis 1 oder "1:0" entsprechend den Aufrufen.

### UO.ApiParameterExists — 3

```vb
# UO.ApiParameterExists — 3
#
# Prüft einen intrinsischen Wert oder Objektselektor.
#
# Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine
# Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

SUB Main()
    # Beispiel 3 definiert den gesamten Helfer und vergleicht eine entfernte Kurzform oder
    # unbekannte Arity mit einer gültigen Form. name, first, second, count reichen Namen/Anzahl
    # unverändert weiter. Ergebnis 0 für Aufrufe, "0:1" für Werte.

    RETURN CompareNames('GetHP','UO.GetHP')
END SUB

FUNCTION CompareNames(first,second)
    RETURN CStr(UO.ApiParameterExists(first)) + ":" + CStr(UO.ApiParameterExists(second))
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 3 definiert den gesamten Helfer und vergleicht eine entfernte Kurzform oder unbekannte Arity mit einer gültigen Form. name, first, second, count reichen Namen/Anzahl unverändert weiter. Ergebnis 0 für Aufrufe, "0:1" für Werte.

---

[ru](API-UO-ApiParameterExists) · [en](API-UO-ApiParameterExists-en) · [uk](API-UO-ApiParameterExists-uk) · [de](API-UO-ApiParameterExists-de) · [fr](API-UO-ApiParameterExists-fr) · [it](API-UO-ApiParameterExists-it) · [es](API-UO-ApiParameterExists-es) · [zh-tw](API-UO-ApiParameterExists-zh-tw) · [ja](API-UO-ApiParameterExists-ja) · [ko](API-UO-ApiParameterExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
