# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Übersetzt die cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.

## Genaue Syntax

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## Parameter

- `ClilocID` — Obligatorisch ist Integer der ID der lokalisierten Nachricht, nicht der serial des Objekts und nicht der graphic. Beispielsweise ergibt die Zahl row[0] GetTooltipRec.
- `Params` — Obligatorische Array<String>-Ersetzungen in der Reihenfolge ~1_...~, ~2_...~. Ein Skalarwert ist zulässig: Er wird zu einem Array aus einer Zeichenfolge. Für eine Vorlage ohne Parameter können Sie eine leere Zeichenfolge übergeben. Das Element #number verweist auf ein anderes cliloc. Elemente werden in Strings umgewandelt; Es ist vorzuziehen, Zeichenfolgen explizit zu übergeben.

## Rückgabewert

String – übersetzte Vorlage mit Ersetzungen von Params. Wenn kein cliloc-Loader vorhanden ist, wird eine leere Zeichenfolge zurückgegeben. Wenn ID unbekannt ist, gibt der geladene ClilocLoader den Diagnosetext MegaCliloc: missing mit dieser Nummer und ersetzten Parametern zurück. Gibt weder cliloc ID noch ein Erfolgszeichen zurück.

## Verhalten

- Liest Spieldateien und sendet keine Netzwerkanfrage. Params werden durch Tabulatoren verbunden und an ClilocLoader übertragen. Die externe Funktion DWScript hat eine zusätzliche Form ohne Params; In dieser BASIC-Registrierung sind beide Argumente erforderlich.
- Für Objekteigenschaften zuerst GetTooltipRec(ObjID): Nachrichtennummer und Objekt sind unterschiedlich ID. Für den fertigen Text aller Eigenschaften verwenden Sie GetTooltip(ObjID).
- Primärverzeichnis: 

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Übersetzt die cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter. Zu diesem Zeitpunkt werden `GetClilocById` aufgerufen. Liest Spieldateien und sendet keine Netzwerkanfrage. Params werden durch Tabs verbunden und an ClilocLoader übertragen. Die externe Funktion DWScript hat eine zusätzliche Form ohne Params; In dieser BASIC-Registrierung sind beide Argumente erforderlich. Für Objekteigenschaften zuerst GetTooltipRec(ObjID): Nachrichtennummer und Objekt sind unterschiedlich ID. Für den fertigen Text aller Eigenschaften verwenden Sie GetTooltip(ObjID). Primäre Referenz: 

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

Die `GetClilocById`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetClilocById`.

Ergebnis des externen Befehls: String – übersetzte Vorlage mit Ersetzungen von Params. Wenn kein cliloc-Loader vorhanden ist, wird eine leere Zeichenfolge zurückgegeben. Wenn ID unbekannt ist, gibt der geladene ClilocLoader den Diagnosetext MegaCliloc: missing mit dieser Nummer und ersetzten Parametern zurück. Gibt weder cliloc ID noch ein Erfolgszeichen zurück.


## Beispiele

### Muster ohne Platzhalter

```vb
# Muster ohne Platzhalter
#
# Übersetzt die cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.
#
# String – übersetzte Vorlage mit Ersetzungen von Params. Wenn kein cliloc-Loader vorhanden ist,
# wird eine leere Zeichenfolge zurückgegeben. Wenn ID unbekannt ist, gibt der geladene
# ClilocLoader den Diagnosetext MegaCliloc: missing mit dieser Nummer und ersetzten Parametern
# zurück. Gibt weder cliloc ID noch ein Erfolgszeichen zurück.

SUB Main()
    # ClilocID=1042971 – Beispielnummer; Ersetzen Sie es durch das, was Sie benötigen. Params ist
    # die leere Zeichenfolge, die als einziger leerer Wert übergeben wird.
    # Bei einem Muster ohne Platzhaltermarkierungen ändert ein leerer Parameter den Text nicht. Wenn
    # die Vorlage Daten erwartet, übergeben Sie ein Array wie im folgenden Beispiel.

    # ClilocID=1042971 – Beispielnummer; Ersetzen Sie es durch das, was Sie benötigen. Params ist die leere Zeichenfolge, die als einziger leerer Wert übergeben wird.
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ClilocID=1042971 – Beispielnummer; Ersetzen Sie es durch das, was Sie benötigen. Params ist die leere Zeichenfolge, die als einziger leerer Wert übergeben wird.
- Bei einem Muster ohne Platzhaltermarkierungen ändert ein leerer Parameter den Text nicht. Wenn die Vorlage Daten erwartet, übergeben Sie ein Array wie im folgenden Beispiel.

### Übergeben Sie zwei Werte

```vb
# Übergeben Sie zwei Werte
#
# Übersetzt die cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.
#
# String – übersetzte Vorlage mit Ersetzungen von Params. Wenn kein cliloc-Loader vorhanden ist,
# wird eine leere Zeichenfolge zurückgegeben. Wenn ID unbekannt ist, gibt der geladene
# ClilocLoader den Diagnosetext MegaCliloc: missing mit dieser Nummer und ersetzten Parametern
# zurück. Gibt weder cliloc ID noch ein Erfolgszeichen zurück.

SUB Main()
    # ClilocID=1042971 ist ein Beispiel für eine Vorlage. args[0] und args[1] belegen die Positionen
    # des ersten und zweiten Parameters.
    # Der Index DIM[1] erstellt zwei Elemente: 0 bis 1. Verwenden Sie eine ID-Vorlage, die
    # entsprechende Parameter erwartet.

    # ClilocID=1042971 ist ein Beispiel für eine Vorlage. args[0] und args[1] belegen die Positionen des ersten und zweiten Parameters.
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ClilocID=1042971 ist ein Beispiel für eine Vorlage. args[0] und args[1] belegen die Positionen des ersten und zweiten Parameters.
- Der Index DIM[1] erstellt zwei Elemente: 0 bis 1. Verwenden Sie eine ID-Vorlage, die entsprechende Parameter erwartet.

### Übersetzen Sie die erste Immobilie

```vb
# Übersetzen Sie die erste Immobilie
#
# Übersetzt die cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.
#
# String – übersetzte Vorlage mit Ersetzungen von Params. Wenn kein cliloc-Loader vorhanden ist,
# wird eine leere Zeichenfolge zurückgegeben. Wenn ID unbekannt ist, gibt der geladene
# ClilocLoader den Diagnosetext MegaCliloc: missing mit dieser Nummer und ersetzten Parametern
# zurück. Gibt weder cliloc ID noch ein Erfolgszeichen zurück.

SUB Main()
    # Das erste Argument ist die Eigenschaft clilocID; Das zweite ist sein fertiges Array Params.
    # Es wird geprüft, ob mindestens ein Datensatz vorhanden ist. Alle Parameter werden vom Server
    # empfangen und zusammen mit ihrem ID übertragen.

    # Das erste Argument ist die Eigenschaft clilocID; Das zweite ist sein fertiges Array Params.
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das erste Argument ist die Eigenschaft clilocID; Das zweite ist sein fertiges Array Params.
- Es wird geprüft, ob mindestens ein Datensatz vorhanden ist. Alle Parameter werden vom Server empfangen und zusammen mit ihrem ID übertragen.

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
