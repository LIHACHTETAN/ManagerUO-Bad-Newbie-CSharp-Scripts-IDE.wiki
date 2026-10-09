# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt einen leeren Binärstrom im Speicher für kompatible Anweisungen, z. B. HTTP_Get(URL,stream).

## Genaue Syntax

```text
MemoryStream() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Object MemoryStream, nicht Array und keine Zeichenfolge. Seine Methoden: Length()/Position() geben Integer-Größe/-Position in Bytes zurück; ReadByte() - 0..255 oder -1 am Ende; ToArray() - Array Integer-Bytes. Clear(), Rewind(), SaveToFile(fileName) geben Unit zurück.

## Verhalten

- Es gibt keine Konstruktorparameter. Clear setzt Länge und Position zurück; Rewind platziert eine Position auf 0; ReadByte rückt bei Erfolg ein Byte vor.
- ToArray erstellt eine Kopie aller Bytes, unabhängig von der Leseposition. SaveToFile(fileName) schreibt diese Bytes vollständig in die angegebene Datei und ersetzt dabei den vorherigen Inhalt. Der übergeordnete Ordner muss vorhanden sein.
- Zwei separate MemoryStream() sind unterschiedliche Objekte, auch mit denselben Bytes. Durch die Zuweisung zu einer zweiten Variablen bleibt ein Verweis auf dasselbe Objekt erhalten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Die Erstellung von MemoryStream und die anschließenden Operationen der Beispiele werden analysiert. Der Konstruktor erstellt einen leeren Stream. WriteLn und ReadNumber werden dann explizit für das Objekt aufgerufen.

#### 1. MemoryStream

Erstellt einen leeren Binärstrom im Speicher für kompatible Anweisungen, z. B. HTTP_Get(URL,stream). Es gibt keine Konstruktorparameter. Clear setzt Länge und Position zurück; Rewind platziert eine Position auf 0; ReadByte schaltet bei Erfolg um ein Byte weiter. ToArray erstellt eine Kopie aller Bytes, unabhängig von der Leseposition. SaveToFile(fileName) schreibt diese Bytes vollständig in die angegebene Datei und ersetzt dabei den vorherigen Inhalt. Der übergeordnete Ordner muss vorhanden sein. Zwei separate MemoryStream() sind unterschiedliche Objekte, auch mit denselben Bytes. Durch die Zuweisung zu einer zweiten Variablen bleibt ein Verweis auf dasselbe Objekt erhalten.

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `MemoryStream`.

#### 2. MemoryStreamObject

Die `MemoryStreamObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal MemoryStreamObject() : base("MemoryStream")
        {
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Length", (Func<int>)Length));
            Register(new NativeSubrutineDefinition("Position", (Func<int>)Position));
            Register(new NativeSubrutineDefinition("Rewind", (Action)Rewind));
            Register(new NativeSubrutineDefinition("ReadByte", (Func<int>)ReadByte));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue>)ToArray));
            Register(new NativeSubrutineDefinition("SaveToFile", (Action<string>)SaveToFile));
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; Funktion `MemoryStreamObject`.

Das Ergebnis des externen Befehls ist Object MemoryStream, nicht Array und kein String. Seine Methoden: Length()/Position() geben Integer-Größe/-Position in Bytes zurück; ReadByte() - 0..255 oder -1 am Ende; ToArray() - Array Integer-Bytes. Clear(), Rewind(), SaveToFile(fileName) geben Unit zurück.


## Beispiele

### Überprüfen Sie, ob der Stream leer ist

```vb
# Überprüfen Sie, ob der Stream leer ist
#
# Erstellt einen leeren Binärstrom im Speicher für kompatible Anweisungen, z. B.
# HTTP_Get(URL,stream).
#
# Object MemoryStream, nicht Array und keine Zeichenfolge. Seine Methoden: Length()/Position()
# geben Integer-Größe/-Position in Bytes zurück; ReadByte() - 0..255 oder -1 am Ende; ToArray()
# - Array Integer-Bytes. Clear(), Rewind(), SaveToFile(fileName) geben Unit zurück.

SUB Main()
    # Es gibt keine Argumente; Der neue Stream ist leer.
    # Length() ergibt 0, ReadByte() ergibt -1. -1 ist kein gültiges Byte.

    # Es gibt keine Argumente; Der neue Stream ist leer.
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; Der neue Stream ist leer.
- Length() ergibt 0, ReadByte() ergibt -1. -1 ist kein gültiges Byte.

### Erhalten Sie Binärdaten von HTTP

```vb
# Erhalten Sie Binärdaten von HTTP
#
# Erstellt einen leeren Binärstrom im Speicher für kompatible Anweisungen, z. B.
# HTTP_Get(URL,stream).
#
# Object MemoryStream, nicht Array und keine Zeichenfolge. Seine Methoden: Length()/Position()
# geben Integer-Größe/-Position in Bytes zurück; ReadByte() - 0..255 oder -1 am Ende; ToArray()
# - Array Integer-Bytes. Clear(), Rewind(), SaveToFile(fileName) geben Unit zurück.

SUB Main()
    # HTTP_Get empfängt URL und das Objekt stream. Verwenden Sie Ihr eigenes gewünschtes URL; Bei
    # der Ausführung greift dieses Beispiel auf das Netzwerk zu.
    # ToArray gibt eine Kopie der Bytes zurück, nicht des dekodierten Textes. Die Größe von 0 allein
    # bestätigt nicht eine erfolgreiche HTTP-Antwort; Berücksichtigen Sie den Vertrag HTTP_Get.

    # HTTP_Get empfängt URL und das Objekt stream. Verwenden Sie Ihr eigenes gewünschtes URL; Bei der Ausführung greift dieses Beispiel auf das Netzwerk zu.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- HTTP_Get empfängt URL und das Objekt stream. Verwenden Sie Ihr eigenes gewünschtes URL; Bei der Ausführung greift dieses Beispiel auf das Netzwerk zu.
- ToArray gibt eine Kopie der Bytes zurück, nicht des dekodierten Textes. Die Größe von 0 allein bestätigt nicht eine erfolgreiche HTTP-Antwort; Berücksichtigen Sie den Vertrag HTTP_Get.

### Lesen Sie das erste Byte erneut und löschen Sie es dann

```vb
# Lesen Sie das erste Byte erneut und löschen Sie es dann
#
# Erstellt einen leeren Binärstrom im Speicher für kompatible Anweisungen, z. B.
# HTTP_Get(URL,stream).
#
# Object MemoryStream, nicht Array und keine Zeichenfolge. Seine Methoden: Length()/Position()
# geben Integer-Größe/-Position in Bytes zurück; ReadByte() - 0..255 oder -1 am Ende; ToArray()
# - Array Integer-Bytes. Clear(), Rewind(), SaveToFile(fileName) geben Unit zurück.

SUB Main()
    # Nach HTTP_Get wird vor dem Lesen das Vorhandensein von Bytes überprüft. Rewind gibt die
    # Position an den Anfang zurück.
    # Die beiden Lesungen des ersten Bytes sind gleich; Clear löscht am Ende alle Streamdaten. Das
    # Objekt selbst bleibt für die nächste Anfrage verfügbar.

    # Nach HTTP_Get wird vor dem Lesen das Vorhandensein von Bytes überprüft. Rewind gibt die Position an den Anfang zurück.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    IF stream.Length() > 0 THEN
        VAR first = stream.ReadByte()
        stream.Rewind()
        UO.Print(STR(first = stream.ReadByte()))
    END IF
    stream.Clear()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach HTTP_Get wird vor dem Lesen das Vorhandensein von Bytes überprüft. Rewind gibt die Position an den Anfang zurück.
- Die beiden Lesungen des ersten Bytes sind gleich; Clear löscht am Ende alle Streamdaten. Das Objekt selbst bleibt für die nächste Anfrage verfügbar.

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
