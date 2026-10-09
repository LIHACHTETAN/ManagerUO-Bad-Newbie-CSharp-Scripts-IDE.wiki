# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das Vorhandensein aller Bits einer Maske, eines Teilstrings oder eines Array-Elements, abhängig von der Art der Argumente.

## Genaue Syntax

```text
contains(collection:Any, flag:Any) -> Integer
```

## Parameter

- `collection` — Integer für eine Bitmaske, String für einen Teilstring oder Array für ein Element.
- `flag` — Integer-Maske, String-Teilstring bzw. der gewünschte Array-Wert.

## Rückgabewert

Integer Boolean: 1 – die Bedingung ist erfüllt, 0 – nicht. Für das Paar Integer wird (collection AND mask)=mask geprüft, sodass die Nullmaske immer 1 ergibt. Bei Zeichenfolgen stimmt die leere Teilzeichenfolge überein. Verschachteltes Array und Referenz-Object werden anhand der Referenzidentität verglichen. Ausnahme – Structure: Werte desselben deklarierten Typs mit gleichen Feldern sind gleich; Die Felder Array/Object behalten ihre Vergleichsregeln. Die Suche durchläuft keine verschachtelten Arrays.

## Verhalten

- Der Vergleich externer Elemente verändert die Sammlung nicht. Integer 1 ist gleich Decimal 1.0, aber die Zeichenfolge "1" ist nicht gleich.
- Um den Inhalt zweier verschiedener Arrays zu vergleichen, iterieren Sie explizit über deren Elemente. Die gleiche Form Array bedeutet nicht Gleichheit.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Contains

Überprüft das Vorhandensein aller Bits einer Maske, eines Teilstrings oder eines Array-Elements, abhängig von der Art der Argumente. Der Vergleich externer Elemente verändert die Sammlung nicht. Integer 1 ist gleich Decimal 1.0, aber die Zeichenfolge "1" ist nicht gleich. Um den Inhalt zweier verschiedener Arrays zu vergleichen, iterieren Sie explizit über deren Elemente. Das gleiche Aussehen Array bedeutet nicht Gleichheit.

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Contains`.

Ergebnis des externen Befehls: Integer Boolean: 1 – die Bedingung ist erfüllt, 0 – nicht. Für das Paar Integer wird (collection AND mask)=mask geprüft, sodass die Nullmaske immer 1 ergibt. Bei Zeichenfolgen stimmt die leere Teilzeichenfolge überein. Verschachteltes Array und Referenz-Object werden anhand der Referenzidentität verglichen. Ausnahme – Structure: Werte desselben deklarierten Typs mit gleichen Feldern sind gleich; Die Felder Array/Object behalten ihre Vergleichsregeln. Die Suche durchläuft keine verschachtelten Arrays.


## Beispiele

### Checklistenelement

```vb
# Checklistenelement
#
# Überprüft das Vorhandensein aller Bits einer Maske, eines Teilstrings oder eines
# Array-Elements, abhängig von der Art der Argumente.
#
# Integer Boolean: 1 – die Bedingung ist erfüllt, 0 – nicht. Für das Paar Integer wird
# (collection AND mask)=mask geprüft, sodass die Nullmaske immer 1 ergibt. Bei Zeichenfolgen
# stimmt die leere Teilzeichenfolge überein. Verschachteltes Array und Referenz-Object werden
# anhand der Referenzidentität verglichen. Ausnahme – Structure: Werte desselben deklarierten
# Typs mit gleichen Feldern sind gleich; Die Felder Array/Object behalten ihre Vergleichsregeln.
# Die Suche durchläuft keine verschachtelten Arrays.

SUB Main()
    # DIM values(1) erstellt zwei Elemente. Das erste Argument des Befehls ist Array, das zweite ist
    # die Zahl 20.
    # Eine Übereinstimmung auf der externen Ebene ergibt 1; Der Elementindex wird nicht
    # zurückgegeben.

    # DIM values(1) erstellt zwei Elemente. Das erste Argument des Befehls ist Array, das zweite ist die Zahl 20.
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- DIM values(1) erstellt zwei Elemente. Das erste Argument des Befehls ist Array, das zweite ist die Zahl 20.
- Eine Übereinstimmung auf der externen Ebene ergibt 1; Der Elementindex wird nicht zurückgegeben.

### Verwechseln Sie numerischen Text nicht mit Zahlen

```vb
# Verwechseln Sie numerischen Text nicht mit Zahlen
#
# Überprüft das Vorhandensein aller Bits einer Maske, eines Teilstrings oder eines
# Array-Elements, abhängig von der Art der Argumente.
#
# Integer Boolean: 1 – die Bedingung ist erfüllt, 0 – nicht. Für das Paar Integer wird
# (collection AND mask)=mask geprüft, sodass die Nullmaske immer 1 ergibt. Bei Zeichenfolgen
# stimmt die leere Teilzeichenfolge überein. Verschachteltes Array und Referenz-Object werden
# anhand der Referenzidentität verglichen. Ausnahme – Structure: Werte desselben deklarierten
# Typs mit gleichen Feldern sind gleich; Die Felder Array/Object behalten ihre Vergleichsregeln.
# Die Suche durchläuft keine verschachtelten Arrays.

SUB Main()
    # DIM values(0) erstellt ein Element. Die Suchzeichenfolge "10" unterscheidet sich im Aussehen
    # von Integer 10.
    # Ergebnis 0; Der Befehl führt das implizite val nicht für Zeichenfolgen aus.

    # DIM values(0) erstellt ein Element. Die Suchzeichenfolge "10" unterscheidet sich im Aussehen von Integer 10.
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- DIM values(0) erstellt ein Element. Die Suchzeichenfolge "10" unterscheidet sich im Aussehen von Integer 10.
- Ergebnis 0; Der Befehl führt das implizite val nicht für Zeichenfolgen aus.

### Überprüfen Sie den Verweis auf ein verschachteltes Array

```vb
# Überprüfen Sie den Verweis auf ein verschachteltes Array
#
# Überprüft das Vorhandensein aller Bits einer Maske, eines Teilstrings oder eines
# Array-Elements, abhängig von der Art der Argumente.
#
# Integer Boolean: 1 – die Bedingung ist erfüllt, 0 – nicht. Für das Paar Integer wird
# (collection AND mask)=mask geprüft, sodass die Nullmaske immer 1 ergibt. Bei Zeichenfolgen
# stimmt die leere Teilzeichenfolge überein. Verschachteltes Array und Referenz-Object werden
# anhand der Referenzidentität verglichen. Ausnahme – Structure: Werte desselben deklarierten
# Typs mit gleichen Feldern sind gleich; Die Felder Array/Object behalten ihre Vergleichsregeln.
# Die Suche durchläuft keine verschachtelten Arrays.

SUB Main()
    # outer[0] enthält das gleiche Array child; beide DIM definieren einen einzelnen Index 0.
    # Ergebnis 1. Ein weiteres separat erstelltes Array mit denselben Nummern würde 0 ergeben.

    # outer[0] enthält das gleiche Array child; beide DIM definieren einen einzelnen Index 0.
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- outer[0] enthält das gleiche Array child; beide DIM definieren einen einzelnen Index 0.
- Ergebnis 1. Ein weiteres separat erstelltes Array mit denselben Nummern würde 0 ergeben.

### Bitsatz prüfen

```vb
# Bitsatz prüfen
#
# Überprüft das Vorhandensein aller Bits einer Maske, eines Teilstrings oder eines
# Array-Elements, abhängig von der Art der Argumente.
#
# Integer Boolean: 1 – die Bedingung ist erfüllt, 0 – nicht. Für das Paar Integer wird
# (collection AND mask)=mask geprüft, sodass die Nullmaske immer 1 ergibt. Bei Zeichenfolgen
# stimmt die leere Teilzeichenfolge überein. Verschachteltes Array und Referenz-Object werden
# anhand der Referenzidentität verglichen. Ausnahme – Structure: Werte desselben deklarierten
# Typs mit gleichen Feldern sind gleich; Die Felder Array/Object behalten ihre Vergleichsregeln.
# Die Suche durchläuft keine verschachtelten Arrays.

SUB Main()
    # 7 hat die Bits 1,2,4; Die 3-Maske erfordert gleichzeitig die Bits 1 und 2.
    # Ergebnis 1. Dies ist kein logisches AND zweier wahrer Zahlen.

    # 7 hat die Bits 1,2,4; Die 3-Maske erfordert gleichzeitig die Bits 1 und 2.
    UO.Print(STR(contains(7, 3)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 7 hat die Bits 1,2,4; Die 3-Maske erfordert gleichzeitig die Bits 1 und 2.
- Ergebnis 1. Dies ist kein logisches AND zweier wahrer Zahlen.

### Finden Sie einen Teil einer Zeichenfolge

```vb
# Finden Sie einen Teil einer Zeichenfolge
#
# Überprüft das Vorhandensein aller Bits einer Maske, eines Teilstrings oder eines
# Array-Elements, abhängig von der Art der Argumente.
#
# Integer Boolean: 1 – die Bedingung ist erfüllt, 0 – nicht. Für das Paar Integer wird
# (collection AND mask)=mask geprüft, sodass die Nullmaske immer 1 ergibt. Bei Zeichenfolgen
# stimmt die leere Teilzeichenfolge überein. Verschachteltes Array und Referenz-Object werden
# anhand der Referenzidentität verglichen. Ausnahme – Structure: Werte desselben deklarierten
# Typs mit gleichen Feldern sind gleich; Die Felder Array/Object behalten ihre Vergleichsregeln.
# Die Suche durchläuft keine verschachtelten Arrays.

SUB Main()
    # Beide Argumente sind String, daher wird nach der genauen Teilzeichenfolge gesucht.
    # Ergebnis 1; Bei der Suche wird die Groß-/Kleinschreibung beachtet und die Position wird nicht
    # zurückgegeben.

    # Beide Argumente sind String, daher wird nach der genauen Teilzeichenfolge gesucht.
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Argumente sind String, daher wird nach der genauen Teilzeichenfolge gesucht.
- Ergebnis 1; Bei der Suche wird die Groß-/Kleinschreibung beachtet und die Position wird nicht zurückgegeben.

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
