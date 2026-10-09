# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Berechnet den Rest einer ganzzahligen Division. BASIC verwendet auch den Mod-Operator.

## Genaue Syntax

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## Parameter

- `numerator` — Die vorzeichenbehaftete Ganzzahl int32 ist der Dividend.
- `denominator` — Vorzeichenbehaftete Ganzzahl int32 ist ein Teiler. Null verursacht Fehler BASIC Mod cannot divide by zero.

## Rückgabewert

Integer - Rest. Das Vorzeichen des von Null verschiedenen Restes stimmt mit dem Vorzeichen des Dividenden überein. Der Divisor -1 ergibt 0, einschließlich des Minimums int32.

## Verhalten

- Es wird lokal berechnet, ohne auf eine Serverantwort zu warten.
- Decimal wird in dieser Sprache als double gespeichert: Möglicherweise liegt ein binärer Rechenfehler vor. Dies ist kein dezimaler Finanztyp .NET decimal.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. BasicMod

Berechnet den Rest einer ganzzahligen Division. BASIC verwendet auch den Mod-Operator. Die Fehlerzweige werfen NativeSubrutineException: Die Bedingungen sind im Code angegeben. Es wird lokal berechnet, ohne auf eine Serverantwort zu warten. Decimal wird in dieser Sprache als double gespeichert: Möglicherweise liegt ein binärer Rechenfehler vor. Dies ist kein dezimaler Finanztyp .NET decimal.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicMod`.

Ergebnis des externen Befehls: Integer - Rest. Das Vorzeichen des von Null verschiedenen Restes stimmt mit dem Vorzeichen des Dividenden überein. Der Divisor -1 ergibt 0, einschließlich des Minimums int32.


## Beispiele

### Rest der Teilung

```vb
# Rest der Teilung
#
# Berechnet den Rest einer ganzzahligen Division. BASIC verwendet auch den Mod-Operator.
#
# Integer - Rest. Das Vorzeichen des von Null verschiedenen Restes stimmt mit dem Vorzeichen des
# Dividenden überein. Der Divisor -1 ergibt 0, einschließlich des Minimums int32.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # Erwartetes Ergebnis: 2. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- numerator=17, denominator=5: 17=3*5+2.
- Erwartetes Ergebnis: 2. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

### Negative Dividende

```vb
# Negative Dividende
#
# Berechnet den Rest einer ganzzahligen Division. BASIC verwendet auch den Mod-Operator.
#
# Integer - Rest. Das Vorzeichen des von Null verschiedenen Restes stimmt mit dem Vorzeichen des
# Dividenden überein. Der Divisor -1 ergibt 0, einschließlich des Minimums int32.

SUB Main()
    # numerator=-17, denominator=5. Dies ist ein Rest und nicht immer positiv modulo.
    # Erwartetes Ergebnis: -2. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

    # numerator=-17, denominator=5. Dies ist ein Rest und nicht immer positiv modulo.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- numerator=-17, denominator=5. Dies ist ein Rest und nicht immer positiv modulo.
- Erwartetes Ergebnis: -2. value speichert den zurückgegebenen Wert; Print gibt es nur aus.

### Führen Sie die Aktion alle fünf Zyklen durch

```vb
# Führen Sie die Aktion alle fünf Zyklen durch
#
# Berechnet den Rest einer ganzzahligen Division. BASIC verwendet auch den Mod-Operator.
#
# Integer - Rest. Das Vorzeichen des von Null verschiedenen Restes stimmt mit dem Vorzeichen des
# Dividenden überein. Der Divisor -1 ergibt 0, einschließlich des Minimums int32.

SUB Main()
    # numerator=i – Iterationsnummer, denominator=5 – Periode.
    # Meldungen werden angezeigt, wenn i=5 und i=10. Die Schleife ist endlich und bewegt nichts im
    # Spiel.

    # numerator=i – Iterationsnummer, denominator=5 – Periode.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- numerator=i – Iterationsnummer, denominator=5 – Periode.
- Meldungen werden angezeigt, wenn i=5 und i=10. Die Schleife ist endlich und bewegt nichts im Spiel.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
