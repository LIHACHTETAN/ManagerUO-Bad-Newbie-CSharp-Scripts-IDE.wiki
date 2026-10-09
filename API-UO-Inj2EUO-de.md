# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.

## Genaue Syntax

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## Parameter

- `serialValue` — Nummerieren Sie durch NumberConversions.ToInt, dann unsigned uint, wobei die Bits erhalten bleiben. Für einen Alias ​​besorgen Sie sich zunächst GetSerial/Hex2Int.

## Rückgabewert

String – reguläre Basisziffern 26 mit A=0..Z=25. Null ergibt "A". Dies ist weder hex noch ein Objektname.

## Verhalten

- Der Algorithmus fügt links den Buchstaben A + value % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer Excel A1.
- EUO2Inj führt die umgekehrte Konvertierung in die Zeichenfolge hex durch. Durch die Codierung wird kein Objekt erstellt und nicht vom Client angefordert.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Inj2EUO

Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.

Der Algorithmus fügt links den Buchstaben A + value % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer Excel A1.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Inj2EUO`.

#### 2. EUO2Inj

Der Algorithmus fügt links den Buchstaben A + value % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer Excel A1.

String – reguläre Basisziffern 26 mit A=0..Z=25. Null ergibt "A". Dies ist weder hex noch ein Objektname.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `EUO2Inj`.

EUO2Inj führt die umgekehrte Konvertierung in die Zeichenfolge hex durch. Durch die Codierung wird kein Objekt erstellt und nicht vom Client angefordert.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.
#
# String – reguläre Basisziffern 26 mit A=0..Z=25. Null ergibt "A". Dies ist weder hex noch ein Objektname.

Sub Main()
    # Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.

    # Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.

### Explizite Option

```vb
# Explizite Option
#
# Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.
#
# String – reguläre Basisziffern 26 mit A=0..Z=25. Null ergibt "A". Dies ist weder hex noch ein Objektname.

Sub Main()
    # Der Algorithmus fügt links den Buchstaben A + value % 26 ein und dividiert uint durch 26 zu Null. Das ist Ihr eigenes
    # Projektkonvertierung, nicht Excel A1 Spaltennummer.

    # Der Algorithmus fügt links den Buchstaben A + value % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer Excel A1.
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Algorithmus fügt links den Buchstaben A + value % 26 ein und dividiert uint durch 26 zu Null. Dies ist die eigene Konvertierung des Projekts, nicht die Spaltennummer Excel A1.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Kodiert die 32-Bitzahl serial mit den Buchstaben A..Z für EasyUO.
#
# String – reguläre Basisziffern 26 mit A=0..Z=25. Null ergibt "A". Dies ist weder hex noch ein Objektname.

Sub Main()
    # EUO2Inj führt die umgekehrte Konvertierung in die Zeichenfolge hex durch. Codierung erstellt kein Objekt und tut dies auch nicht
    # fordert es vom Kunden an.

    # EUO2Inj führt die umgekehrte Konvertierung in die Zeichenfolge hex durch. Durch die Codierung wird kein Objekt erstellt und nicht vom Client angefordert.
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- EUO2Inj führt die umgekehrte Konvertierung in die Zeichenfolge hex durch. Durch die Codierung wird kein Objekt erstellt und nicht vom Client angefordert.

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
