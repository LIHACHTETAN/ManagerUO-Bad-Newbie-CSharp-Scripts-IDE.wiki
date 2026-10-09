# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Int(value) rundet eine Basic-Zahl in Richtung minus unendlich ab.

## Genaue Syntax

```text
Int(value:Any) -> Integer
```

## Parameter

- `value` — Ein erforderlicher Integer/Decimal-Wert oder Zahlentext mit Dezimalpunkt, unabhängig von der Sprache. Ungültiger Text, Array, Object und Unit werden 0; Eingaben vorher mit IsNumeric prüfen.

## Rückgabewert

Integer: floor(value), etwa 2.9 -> 2 und -2.9 -> -3. Das Ergebnis muss in einen vorzeichenbehafteten Int32 passen; nichtendliche Werte und Bereichsüberschreitungen vermeiden. Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen. NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

## Verhalten

- Lokale Berechnung ohne Spielabfrage. Ein fehlendes Argument ist ein Fehler. Attribute werden durch UO.Int()/UO.Str() gelesen, nicht Int()/Str(). Int verwendet BasicDouble und Math.Floor; Str wählt InternalSubrutines.Str nach dem Typ und formatiert sprachunabhängig.
- Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen. NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Register

Int(value) rundet die Zahl Basic auf minus unendlich ab. Beide Funktionen werden lokal ohne Bezug zum Spiel ausgewertet. Das Fehlen eines Arguments ist ein Fehler. Int() und Str() lesen keine Merkmale: Hierfür werden UO.Int() und UO.Str() verwendet. Int geht durch BasicDouble und Math.Floor; Str wählt den entsprechenden InternalSubrutines.Str mit sprachunabhängiger Formatierung aus. Nach dem Runden sollte das Ergebnis endgültig sein und sich in -2147483648..2147483647 befinden. NaN, Unendlich und das Überschreiten dieses Bereichs verursachen einen Laufzeitfehler, der in TRY/CATCH verfügbar ist; FINALLY läuft. Wenn ein Fehler auftritt, ändert die Zuweisung den vorherigen Wert der Variablen nicht. Die Zahl wird nicht abgeschnitten oder durch den Mindestwert Integer ersetzt. Diese Regel gilt für CInt, CLng, Int und Fix; Falscher Text wird nach der gleichen Regel in 0 umgewandelt.

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

Ergebnis des externen Befehls: Integer: floor(value), zum Beispiel 2.9 -> 2, -2.9 -> -3. Die gerundete Zahl muss in das vorzeichenbehaftete Int32 passen; Verwenden Sie nicht Unendlich, NaN und Überbereich. Nach dem Runden sollte das Ergebnis endgültig sein und sich in -2147483648..2147483647 befinden. NaN, Unendlich und das Überschreiten dieses Bereichs verursachen einen Laufzeitfehler, der in TRY/CATCH verfügbar ist; FINALLY läuft. Wenn ein Fehler auftritt, ändert die Zuweisung den vorherigen Wert der Variablen nicht. Die Zahl wird nicht abgeschnitten oder durch die Mindestzahl Integer ersetzt. Diese Regel gilt für CInt, CLng, Int und Fix; Falscher Text wird nach der gleichen Regel in 0 konvertiert.


## Beispiele

### Int — 1

```vb
# Int — 1
#
# Int(value) rundet eine Basic-Zahl in Richtung minus unendlich ab.
#
# Integer: floor(value), etwa 2.9 -> 2 und -2.9 -> -3. Das Ergebnis muss in einen
# vorzeichenbehafteten Int32 passen; nichtendliche Werte und Bereichsüberschreitungen vermeiden.
# Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen.
# NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren
# Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den
# bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten
# Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

SUB Main()
    # value=2.9. Abrunden ergibt Integer 2, den Main zurückgibt.

    RETURN Int(2.9)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=2.9. Abrunden ergibt Integer 2, den Main zurückgibt.

### Int — 2

```vb
# Int — 2
#
# Int(value) rundet eine Basic-Zahl in Richtung minus unendlich ab.
#
# Integer: floor(value), etwa 2.9 -> 2 und -2.9 -> -3. Das Ergebnis muss in einen
# vorzeichenbehafteten Int32 passen; nichtendliche Werte und Bereichsüberschreitungen vermeiden.
# Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen.
# NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren
# Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den
# bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten
# Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

SUB Main()
    # value=-2.9. Abrunden ergibt -3; Abschneiden in Richtung null ergäbe -2. Main liefert Integer
    # -3.

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=-2.9. Abrunden ergibt -3; Abschneiden in Richtung null ergäbe -2. Main liefert Integer -3.

### Int — 3

```vb
# Int — 3
#
# Int(value) rundet eine Basic-Zahl in Richtung minus unendlich ab.
#
# Integer: floor(value), etwa 2.9 -> 2 und -2.9 -> -3. Das Ergebnis muss in einen
# vorzeichenbehafteten Int32 passen; nichtendliche Werte und Bereichsüberschreitungen vermeiden.
# Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen.
# NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren
# Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den
# bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten
# Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

SUB Main()
    # WholeUnits erhält total=27, size=5. Bei size<=0 kommt 0 zurück; sonst rundet Int(total/size)
    # die 5.4 ab. Main liefert 5 ganze Einheiten. Hilfsfunktion und beide Parameter sind vollständig
    # definiert.

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WholeUnits erhält total=27, size=5. Bei size<=0 kommt 0 zurück; sonst rundet Int(total/size) die 5.4 ab. Main liefert 5 ganze Einheiten. Hilfsfunktion und beide Parameter sind vollständig definiert.

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
