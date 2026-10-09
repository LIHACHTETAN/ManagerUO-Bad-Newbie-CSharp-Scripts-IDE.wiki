# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löst den Objektnamen in seinen serial auf und formatiert serial als hex-Zeichenfolge.

## Genaue Syntax

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## Parameter

- `id` — Optionale Zeichenfolge: Standardalias, Name AddObject oder numerischer Text (dezimal/hex). Ohne Argument wird serial des aktuellen Zeichens verwendet.

## Rückgabewert

String der Form "0x40001234" ist ein eindeutiges serial/ID-Objekt mit acht hex-Ziffern nach 0x. Der nicht aufgelöste Name wird durch "0x00000000" angegeben. Das ist nicht type. Numerischer Text wird auch dann formatiert, wenn kein solches Objekt geladen ist; GetSerial prüft Exists selbst nicht.

## Verhalten

- Aliasnamen werden aus dem aktuellen Skript-/Client-Status gelesen. Der gespeicherte String serial ändert sich nicht automatisch, wenn der Alias ​​später auf ein anderes Objekt zeigt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetSerial

Löst den Objektnamen in seinen serial auf und formatiert serial als hex-Zeichenfolge. Aliasnamen werden aus dem aktuellen Skript-/Client-Status gelesen. Die gespeicherte Zeichenfolge serial ändert sich nicht automatisch, wenn der Alias ​​später auf ein anderes Objekt zeigt.

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetSerial`.

#### 2. GetSerial

Die `GetSerial`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetSerial`.

Ergebnis des externen Befehls: String der Form "0x40001234" – ein eindeutiges serial/ID-Objekt, acht hex-Ziffern nach 0x. Der nicht aufgelöste Name wird durch "0x00000000" angegeben. Das ist nicht type. Numerischer Text wird auch dann formatiert, wenn kein solches Objekt geladen ist; GetSerial prüft Exists selbst nicht.


## Beispiele

### Holen Sie sich ID Ihren Charakter

```vb
# Holen Sie sich ID Ihren Charakter
#
# Löst den Objektnamen in seinen serial auf und formatiert serial als hex-Zeichenfolge.
#
# String der Form "0x40001234" ist ein eindeutiges serial/ID-Objekt mit acht hex-Ziffern nach
# 0x. Der nicht aufgelöste Name wird durch "0x00000000" angegeben. Das ist nicht type.
# Numerischer Text wird auch dann formatiert, wenn kein solches Objekt geladen ist; GetSerial
# prüft Exists selbst nicht.

SUB Main()
    # Es sind keine Parameter vorhanden, self ist ausgewählt.
    # serial - hex-Zeichenfolge. Der Wert 0x00000000 bedeutet das Fehlen eines serial-Zeichens.

    # Es sind keine Parameter vorhanden, self ist ausgewählt.
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es sind keine Parameter vorhanden, self ist ausgewählt.
- serial - hex-Zeichenfolge. Der Wert 0x00000000 bedeutet das Fehlen eines serial-Zeichens.

### Es ist sicher, den von Ihnen gewählten Nachnamen zu verwenden

```vb
# Es ist sicher, den von Ihnen gewählten Nachnamen zu verwenden
#
# Löst den Objektnamen in seinen serial auf und formatiert serial als hex-Zeichenfolge.
#
# String der Form "0x40001234" ist ein eindeutiges serial/ID-Objekt mit acht hex-Ziffern nach
# 0x. Der nicht aufgelöste Name wird durch "0x00000000" angegeben. Das ist nicht type.
# Numerischer Text wird auch dann formatiert, wenn kein solches Objekt geladen ist; GetSerial
# prüft Exists selbst nicht.

SUB Main()
    # id="lasttarget" wird zu serial des letzten Ziels aufgelöst.
    # Exists prüft, ob das Objekt vorhanden ist, GetName liest seinen dem Client bekannten Namen.

    # id="lasttarget" wird zu serial des letzten Ziels aufgelöst.
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id="lasttarget" wird zu serial des letzten Ziels aufgelöst.
- Exists prüft, ob das Objekt vorhanden ist, GetName liest seinen dem Client bekannten Namen.

### Vergleichen Sie numerische Darstellungen

```vb
# Vergleichen Sie numerische Darstellungen
#
# Löst den Objektnamen in seinen serial auf und formatiert serial als hex-Zeichenfolge.
#
# String der Form "0x40001234" ist ein eindeutiges serial/ID-Objekt mit acht hex-Ziffern nach
# 0x. Der nicht aufgelöste Name wird durch "0x00000000" angegeben. Das ist nicht type.
# Numerischer Text wird auch dann formatiert, wenn kein solches Objekt geladen ist; GetSerial
# prüft Exists selbst nicht.

SUB Main()
    # id ist eine Zeichenfolge mit Dezimalzahl serial 1073746484.
    # Das Ergebnis 0x40001234 zeigt die Formatierung. Dies ist ein Beispiel für eine Zahl, sie
    # erstellt kein Objekt und garantiert nicht dessen Existenz.

    # id ist eine Zeichenfolge mit Dezimalzahl serial 1073746484.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id ist eine Zeichenfolge mit Dezimalzahl serial 1073746484.
- Das Ergebnis 0x40001234 zeigt die Formatierung. Dies ist ein Beispiel für eine Zahl, sie erstellt kein Objekt und garantiert nicht dessen Existenz.

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
