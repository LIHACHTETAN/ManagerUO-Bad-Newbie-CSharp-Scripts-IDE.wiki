# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt einen pseudozufälligen Bruch mit Sequenzkontrolle zurück.

## Genaue Syntax

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## Parameter

- `seedMode` — Optionale Nummer. >0 oder Abwesenheit – die nächste Nummer; 0 – den letzten wiederholen (erstellt ihn beim ersten Aufruf); <0 – initialisiert die Sequenz mit diesem Wert neu und gibt ihre erste Nummer zurück.

## Rückgabewert

Decimal im Halbintervall [0,1): 0 ist akzeptabel, 1 wird nicht zurückgegeben. Dies ist kein zufälliges Ganzes. Die Sequenz gehört zum aktuellen runtime und ist nicht für die Kryptographie gedacht.

## Verhalten

- Ein negativer Wert setzt den Generator jedes Mal zurück. Um nach Rnd(-123) fortzufahren, rufen Sie Rnd() oder Rnd(1) auf, anstatt erneut Rnd(-123).
- Für ganze Zahlen im inklusiven Bereich verwenden Sie Random(min,max).

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. BasicRnd

Gibt einen pseudozufälligen Bruch mit Sequenzkontrolle zurück. Ein negativer Wert setzt den Generator jedes Mal zurück. Um nach Rnd(-123) fortzufahren, rufen Sie Rnd() oder Rnd(1) auf, anstatt erneut Rnd(-123). Für ganze Zahlen im inklusiven Bereich verwenden Sie Random(min,max).

```csharp
private double BasicRnd() => BasicRnd(1d);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicRnd`.

#### 2. BasicRnd

Die `BasicRnd`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicRnd`.

#### 3. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

#### 4. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

Ergebnis des externen Befehls: Decimal im Halbintervall [0,1): 0 ist akzeptabel, 1 wird nicht zurückgegeben. Dies ist kein zufälliges Ganzes. Die Sequenz gehört zum aktuellen runtime und ist nicht für die Kryptographie gedacht.


## Beispiele

### Neuer Zufallsbruch

```vb
# Neuer Zufallsbruch
#
# Gibt einen pseudozufälligen Bruch mit Sequenzkontrolle zurück.
#
# Decimal im Halbintervall [0,1): 0 ist akzeptabel, 1 wird nicht zurückgegeben. Dies ist kein
# zufälliges Ganzes. Die Sequenz gehört zum aktuellen runtime und ist nicht für die
# Kryptographie gedacht.

SUB Main()
    # Es gibt keine Argumente: Das nächste Element der Sequenz wird genommen.
    # Das Ergebnis ist nicht kleiner als 0 und streng genommen kleiner als 1.

    # Es gibt keine Argumente: Das nächste Element der Sequenz wird genommen.
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente: Das nächste Element der Sequenz wird genommen.
- Das Ergebnis ist nicht kleiner als 0 und streng genommen kleiner als 1.

### Letztes Ergebnis wiederholen

```vb
# Letztes Ergebnis wiederholen
#
# Gibt einen pseudozufälligen Bruch mit Sequenzkontrolle zurück.
#
# Decimal im Halbintervall [0,1): 0 ist akzeptabel, 1 wird nicht zurückgegeben. Dies ist kein
# zufälliges Ganzes. Die Sequenz gehört zum aktuellen runtime und ist nicht für die
# Kryptographie gedacht.

SUB Main()
    # seedMode=0 wiederholt das bereits erstellte Ergebnis.
    # Der Vergleich ergibt 1, wenn zwischen diesen Zeilen kein anderer Aufruf von Rnd im selben
    # runtime stattgefunden hat.

    # seedMode=0 wiederholt das bereits erstellte Ergebnis.
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- seedMode=0 wiederholt das bereits erstellte Ergebnis.
- Der Vergleich ergibt 1, wenn zwischen diesen Zeilen kein anderer Aufruf von Rnd im selben runtime stattgefunden hat.

### Spielbare Sequenz

```vb
# Spielbare Sequenz
#
# Gibt einen pseudozufälligen Bruch mit Sequenzkontrolle zurück.
#
# Decimal im Halbintervall [0,1): 0 ist akzeptabel, 1 wird nicht zurückgegeben. Dies ist kein
# zufälliges Ganzes. Die Sequenz gehört zum aktuellen runtime und ist nicht für die
# Kryptographie gedacht.

SUB Main()
    # -123 setzt die Sequenz zurück; ein Aufruf ohne Argument setzt ihn fort.
    # Der erste und repeated werden zusammenfallen. Wiederholtes Zurücksetzen erzeugt kein second.

    # -123 setzt die Sequenz zurück; ein Aufruf ohne Argument setzt ihn fort.
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- -123 setzt die Sequenz zurück; ein Aufruf ohne Argument setzt ihn fort.
- Der erste und repeated werden zusammenfallen. Wiederholtes Zurücksetzen erzeugt kein second.

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
