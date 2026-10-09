# UO.ApiSignatureExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft einen nativen Namen mit einer Argumentanzahl.

## Genaue Syntax

```text
UO.ApiSignatureExists(name:String, argumentCount:Integer) -> Integer
```

## Parameter

- `name` — Erforderlicher String: exakter registrierter Name, kein Aufrufausdruck. Großschreibung und äußere Leerzeichen egal; UO. wird nicht ergänzt. Leer/unbekannt ergibt 0. Eigene Prozeduren zählen nicht.
- `argumentCount` — Erforderlicher Integer: gesamte Anzahl positionsgebundener Argumente einschließlich expliziter optionaler Werte. Negativ/nicht unterstützt ergibt 0. Werttypen werden nicht geprüft.

## Rückgabewert

Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

## Verhalten

- Groß-/Kleinschreibung ist egal. InjectionApi registriert Basic ohne Präfix, InjectionApiUO das Spiel mit UO. Alte Kurzaufrufe erzeugen SC005 mit UO.-Vorschlag; kein stiller Ersatz wird ausgeführt. Attributwerte benötigen ebenfalls UO. ApiNameExists, ApiSignatureExists und ApiParameterExists entfernen äußere Leerzeichen und prüfen den exakten registrierten Namen ohne Präfixergänzung. Sie lesen Metadaten, keinen Serverzustand. Der VB.NET-Reflexionsoperator GetType(TypeName) fehlt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ApiSignatureExists

Testet die Registrierung eines Namens mit der angegebenen Anzahl von Argumenten. Die Groß-/Kleinschreibung von Namen ist nicht wichtig. InjectionApi registriert die Basic-Bibliothek ohne Präfix, InjectionApiUO registriert Spielaufrufe mit UO. Beim alten Kurzaufruf gibt der Analysator SC005 aus und schlägt den registrierten Ersatz UO vor.; Es gibt keine versteckte Ausführung des alten Aufrufs. Charakterstatistikwerte erfordern ebenfalls UO. ApiNameExists, ApiSignatureExists und ApiParameterExists entfernen Leerzeichen an den Rändern und überprüfen den genauen registrierten Namen, ohne ein Präfix hinzuzufügen. Dies ist eine Überprüfung der Metadaten, nicht des Serverstatus. Der Reflexionsoperator VB.NET GetType(TypeName) ist in der Engine nicht implementiert.

```csharp
public int ApiSignatureExists(string name, int argumentCount)
            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ApiSignatureExists`.

Ergebnis des externen Befehls: Integer 1 falls Registrierung vorhanden, sonst 0. Vergleiche mit TRUE/FALSE oder 1/0 sind akzeptabel. Das Ergebnis bestätigt nicht die Existenz des Spielobjekts, den Erfolg der Aktion oder die Auflösung des Servers.


## Beispiele

### UO.ApiSignatureExists — 1

```vb
# UO.ApiSignatureExists — 1
#
# Prüft einen nativen Namen mit einer Argumentanzahl.
#
# Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine
# Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

SUB Main()
    # Beispiel 1 prüft einen expliziten UO.-Spielnamen und liefert 1. Name und gegebenenfalls
    # Argumentanzahl stehen im Aufruf.

    RETURN UO.ApiSignatureExists('UO.GetType',1)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 1 prüft einen expliziten UO.-Spielnamen und liefert 1. Name und gegebenenfalls Argumentanzahl stehen im Aufruf.

### UO.ApiSignatureExists — 2

```vb
# UO.ApiSignatureExists — 2
#
# Prüft einen nativen Namen mit einer Argumentanzahl.
#
# Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine
# Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

SUB Main()
    # Beispiel 2 prüft Basic oder einen Selektor: Int(value) existiert, Int() nicht; backpack ist
    # ein Selektor. Ergebnis 1 oder "1:0" entsprechend den Aufrufen.

    RETURN CStr(UO.ApiSignatureExists('Int',1)) + ':' + CStr(UO.ApiSignatureExists('Int',0))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 2 prüft Basic oder einen Selektor: Int(value) existiert, Int() nicht; backpack ist ein Selektor. Ergebnis 1 oder "1:0" entsprechend den Aufrufen.

### UO.ApiSignatureExists — 3

```vb
# UO.ApiSignatureExists — 3
#
# Prüft einen nativen Namen mit einer Argumentanzahl.
#
# Integer 1 bei vorhandener Registrierung, sonst 0; vergleichbar mit TRUE/FALSE oder 1/0. Keine
# Bestätigung eines Objekts, Aktionserfolgs oder einer Servererlaubnis.

SUB Main()
    # Beispiel 3 definiert den gesamten Helfer und vergleicht eine entfernte Kurzform oder
    # unbekannte Arity mit einer gültigen Form. name, first, second, count reichen Namen/Anzahl
    # unverändert weiter. Ergebnis 0 für Aufrufe, "0:1" für Werte.

    RETURN CheckForm('UO.GetType',0)
END SUB

FUNCTION CheckForm(name,count)
    RETURN UO.ApiSignatureExists(name,count)
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Beispiel 3 definiert den gesamten Helfer und vergleicht eine entfernte Kurzform oder unbekannte Arity mit einer gültigen Form. name, first, second, count reichen Namen/Anzahl unverändert weiter. Ergebnis 0 für Aufrufe, "0:1" für Werte.

---

[ru](API-UO-ApiSignatureExists) · [en](API-UO-ApiSignatureExists-en) · [uk](API-UO-ApiSignatureExists-uk) · [de](API-UO-ApiSignatureExists-de) · [fr](API-UO-ApiSignatureExists-fr) · [it](API-UO-ApiSignatureExists-it) · [es](API-UO-ApiSignatureExists-es) · [zh-tw](API-UO-ApiSignatureExists-zh-tw) · [ja](API-UO-ApiSignatureExists-ja) · [ko](API-UO-ApiSignatureExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
