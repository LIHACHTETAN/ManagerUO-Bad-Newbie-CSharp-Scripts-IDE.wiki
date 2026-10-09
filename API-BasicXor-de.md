# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Logisches Exklusiv-ODER zweier numerischer Bedingungen. Dies ist keine bitweise XOR-Maske.

## Genaue Syntax

```text
BasicXor(left:Any, right:Any) -> Integer
```

## Parameter

- `left` — Die Zahl Integer/Decimal oder eine Zahlenfolge mit einem Punkt und einem optionalen Exponenten, z. B. "-1.25e2". Die Konvertierung erfolgt unabhängig von der Schnittstellensprache. Die nicht erkannten Zeichenfolgen Unit, Array und Object werden in 0 konvertiert. Überprüfen Sie für Benutzereingaben zuerst IsNumeric.
- `right` — Die Zahl Integer/Decimal oder eine Zahlenfolge mit einem Punkt und einem optionalen Exponenten, z. B. "-1.25e2". Die Konvertierung erfolgt unabhängig von der Schnittstellensprache. Die nicht erkannten Zeichenfolgen Unit, Array und Object werden in 0 konvertiert. Überprüfen Sie für Benutzereingaben zuerst IsNumeric.

## Rückgabewert

Integer 1, wenn genau eines der beiden konvertierten Argumente ungleich Null ist. In anderen Fällen 0. BasicXor(2,4)=0: beide Argumente sind wahr, das bitweise Ergebnis 6 ist nicht hier.

## Verhalten

- Es wird lokal berechnet, ohne auf eine Serverantwort zu warten.
- Decimal wird in dieser Sprache als double gespeichert: Möglicherweise liegt ein binärer Rechenfehler vor. Dies ist kein dezimaler Finanztyp .NET decimal.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. BasicXor

Logisches Exklusiv-ODER zweier numerischer Bedingungen. Dies ist keine bitweise XOR-Maske. Es wird lokal berechnet, ohne auf eine Serverantwort zu warten. Decimal wird in dieser Sprache als double gespeichert: Möglicherweise liegt ein binärer Rechenfehler vor. Dies ist kein dezimaler Finanztyp .NET decimal.

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicXor`.

Das Ergebnis des externen Befehls ist: Integer 1, wenn genau eines der beiden konvertierten Argumente ungleich Null ist. In anderen Fällen 0. BasicXor(2,4)=0: beide Argumente sind wahr, das bitweise Ergebnis 6 ist nicht hier.


## Beispiele

### Eine wahre Bedingung

```vb
# Eine wahre Bedingung
#
# Logisches Exklusiv-ODER zweier numerischer Bedingungen. Dies ist keine bitweise XOR-Maske.
#
# Integer 1, wenn genau eines der beiden konvertierten Argumente ungleich Null ist. In anderen
# Fällen 0. BasicXor(2,4)=0: beide Argumente sind wahr, das bitweise Ergebnis 6 ist nicht hier.

SUB Main()
    # left=1 ist wahr, right=0 ist falsch.
    # Erwartetes Ergebnis: 1. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

    # left=1 ist wahr, right=0 ist falsch.
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- left=1 ist wahr, right=0 ist falsch.
- Erwartetes Ergebnis: 1. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

### Zwei Zahlen ungleich Null

```vb
# Zwei Zahlen ungleich Null
#
# Logisches Exklusiv-ODER zweier numerischer Bedingungen. Dies ist keine bitweise XOR-Maske.
#
# Integer 1, wenn genau eines der beiden konvertierten Argumente ungleich Null ist. In anderen
# Fällen 0. BasicXor(2,4)=0: beide Argumente sind wahr, das bitweise Ergebnis 6 ist nicht hier.

SUB Main()
    # Beide Werte gelten als wahr.
    # Erwartetes Ergebnis: 0. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

    # Beide Werte gelten als wahr.
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Werte gelten als wahr.
- Erwartetes Ergebnis: 0. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

### Erlauben Sie genau einen Modus

```vb
# Erlauben Sie genau einen Modus
#
# Logisches Exklusiv-ODER zweier numerischer Bedingungen. Dies ist keine bitweise XOR-Maske.
#
# Integer 1, wenn genau eines der beiden konvertierten Argumente ungleich Null ist. In anderen
# Fällen 0. BasicXor(2,4)=0: beide Argumente sind wahr, das bitweise Ergebnis 6 ist nicht hier.

SUB Main()
    # left=buyMode und right=sellMode sind Skript-Flags.
    # Beide 0 oder beide ungleich Null fallen in ELSE; Die Funktion löst keinen Kauf oder Verkauf
    # aus.

    # left=buyMode und right=sellMode sind Skript-Flags.
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- left=buyMode und right=sellMode sind Skript-Flags.
- Beide 0 oder beide ungleich Null fallen in ELSE; Die Funktion löst keinen Kauf oder Verkauf aus.

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
