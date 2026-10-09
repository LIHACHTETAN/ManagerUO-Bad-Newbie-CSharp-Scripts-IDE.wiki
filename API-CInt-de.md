# CInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Rundet auf eine ganze Zahl, etwa für eine berechnete Wartezeit oder Gegenstandsgrenze.

## Genaue Syntax

```text
CInt(value:Any) -> Integer
```

## Parameter

- `value` — Ein erforderlicher Integer/Decimal oder numerischer String mit Punkt und optionalem Exponenten, unabhängig von der Sprache. "0x0EED" ist hier kein Zahlentext. Ungültiger Text, Array, Object und Unit werden 0. Eingaben mit IsNumeric prüfen.

## Rückgabewert

Integer mit 32 Bit und Vorzeichen: halbe Werte werden von null weg gerundet, 2.5 -> 3, -2.5 -> -3. CInt und CLng sind gleich implementiert; CLng erzeugt keine 64 Bit. Endliche Eingaben verwenden, deren gerundetes Ergebnis in -2147483648..2147483647 liegt. Kein Boolean-Ergebnis. Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen. NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

## Verhalten

- Lokale Berechnung ohne Paket, Ziel oder Spielaktion. BasicDouble liest Zahlentext zunächst sprachunabhängig. Die Regeln dieses Motors unterscheiden sich von VB.NET. Decimal speichert double; CInt/CLng runden halbe Werte von null weg.
- Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen. NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

### Interne Funktionen: vom Aufruf zum Ergebnis

Lokale Berechnung ohne Paket, Ziel oder Spielaktion. BasicDouble liest Zahlentext zunächst sprachunabhängig. Die Regeln dieses Motors unterscheiden sich von VB.NET. Decimal speichert double; CInt/CLng runden halbe Werte von null weg.

#### 1. BasicDouble

Ein erforderlicher Integer/Decimal oder numerischer String mit Punkt und optionalem Exponenten, unabhängig von der Sprache. "0x0EED" ist hier kein Zahlentext. Ungültiger Text, Array, Object und Unit werden 0. Eingaben mit IsNumeric prüfen.

Decimal / double

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicDouble`.

#### 2. Register

Rundet auf eine ganze Zahl, etwa für eine berechnete Wartezeit oder Gegenstandsgrenze.

Integer mit 32 Bit und Vorzeichen: halbe Werte werden von null weg gerundet, 2.5 -> 3, -2.5 -> -3. CInt und CLng sind gleich implementiert; CLng erzeugt keine 64 Bit. Endliche Eingaben verwenden, deren gerundetes Ergebnis in -2147483648..2147483647 liegt. Kein Boolean-Ergebnis.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

#### 3. BasicInteger

Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen. NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

Integer / TRY / CATCH / FINALLY

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicInteger`.




## Beispiele

### CInt — 1

```vb
# CInt — 1
#
# Rundet auf eine ganze Zahl, etwa für eine berechnete Wartezeit oder Gegenstandsgrenze.
#
# Integer mit 32 Bit und Vorzeichen: halbe Werte werden von null weg gerundet, 2.5 -> 3, -2.5 ->
# -3. CInt und CLng sind gleich implementiert; CLng erzeugt keine 64 Bit. Endliche Eingaben
# verwenden, deren gerundetes Ergebnis in -2147483648..2147483647 liegt. Kein Boolean-Ergebnis.
# Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen.
# NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren
# Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den
# bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten
# Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

SUB Main()
    # value=2.5. Main liefert Integer 3 durch Rundung von null weg, nicht 2 durch Rundung zur
    # geraden Zahl.

    RETURN CInt(2.5)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value=2.5. Main liefert Integer 3 durch Rundung von null weg, nicht 2 durch Rundung zur geraden Zahl.

### CInt — 2

```vb
# CInt — 2
#
# Rundet auf eine ganze Zahl, etwa für eine berechnete Wartezeit oder Gegenstandsgrenze.
#
# Integer mit 32 Bit und Vorzeichen: halbe Werte werden von null weg gerundet, 2.5 -> 3, -2.5 ->
# -3. CInt und CLng sind gleich implementiert; CLng erzeugt keine 64 Bit. Endliche Eingaben
# verwenden, deren gerundetes Ergebnis in -2147483648..2147483647 liegt. Kein Boolean-Ergebnis.
# Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen.
# NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren
# Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den
# bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten
# Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

SUB Main()
    # offset=-2.5 ist eine vorzeichenbehaftete Koordinatenverschiebung. Main liefert -3, ohne die
    # Figur zu bewegen.

    VAR offset = -2.5
    RETURN CInt(offset)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- offset=-2.5 ist eine vorzeichenbehaftete Koordinatenverschiebung. Main liefert -3, ohne die Figur zu bewegen.

### CInt — 3

```vb
# CInt — 3
#
# Rundet auf eine ganze Zahl, etwa für eine berechnete Wartezeit oder Gegenstandsgrenze.
#
# Integer mit 32 Bit und Vorzeichen: halbe Werte werden von null weg gerundet, 2.5 -> 3, -2.5 ->
# -3. CInt und CLng sind gleich implementiert; CLng erzeugt keine 64 Bit. Endliche Eingaben
# verwenden, deren gerundetes Ergebnis in -2147483648..2147483647 liegt. Kein Boolean-Ergebnis.
# Nach dem Runden muss das Ergebnis endlich sein und zwischen -2147483648 und 2147483647 liegen.
# NaN, Unendlichkeit und Bereichsüberschreitungen lösen einen mit TRY/CATCH abfangbaren
# Laufzeitfehler aus; FINALLY wird ausgeführt. Eine fehlgeschlagene Zuweisung lässt den
# bisherigen Variablenwert unverändert. Es gibt weder Begrenzung noch Ersatz durch den kleinsten
# Integer. Dies gilt für CInt, CLng, Int und Fix; ungültiger Text wird weiterhin zu 0.

SUB Main()
    # ReadDelay erhält secondsText="0.35". IsNumeric prüft die Schreibweise, CDbl liest Sekunden.
    # Ungültiger Text, NaN oder Werte außerhalb 0.1..5 Sekunden liefern -1. Sonst wird mit 1000
    # multipliziert und gerundet: Main liefert 350 Millisekunden. Die Funktion bereitet eine
    # Wartezeit vor, wartet aber nicht.

    RETURN ReadDelay("0.35")
END SUB

SUB ReadDelay(secondsText)
    IF NOT IsNumeric(secondsText) THEN
        RETURN -1
    END IF
    VAR seconds = CDbl(secondsText)
    IF CStr(seconds) = "NaN" OR seconds < 0.1 OR seconds > 5 THEN
        RETURN -1
    END IF
    RETURN CInt(seconds * 1000)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ReadDelay erhält secondsText="0.35". IsNumeric prüft die Schreibweise, CDbl liest Sekunden. Ungültiger Text, NaN oder Werte außerhalb 0.1..5 Sekunden liefern -1. Sonst wird mit 1000 multipliziert und gerundet: Main liefert 350 Millisekunden. Die Funktion bereitet eine Wartezeit vor, wartet aber nicht.

---

[ru](API-CInt) · [en](API-CInt-en) · [uk](API-CInt-uk) · [de](API-CInt-de) · [fr](API-CInt-fr) · [it](API-CInt-it) · [es](API-CInt-es) · [zh-tw](API-CInt-zh-tw) · [ja](API-CInt-ja) · [ko](API-CInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
