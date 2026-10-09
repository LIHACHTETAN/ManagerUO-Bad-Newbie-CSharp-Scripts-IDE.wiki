# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt ein Objekt zum zeilenweisen Lesen von Ganzzahlen und zum Schreiben in eine lokale Datei. Der Aufruf File selbst öffnet die Datei nicht.

## Genaue Syntax

```text
File(fileName:Any) -> Any
```

## Parameter

- `fileName` — Pfad zur Datei als String. Ein absoluter Pfad wählt einen genauen Ort aus; relative wird aus dem Arbeitsverzeichnis des Clientprozesses aufgelöst. Der übergeordnete Ordner muss vorhanden sein.

## Rückgabewert

Object mit den Methoden Open(), Create(), Close(), WriteLn(value), ReadNumber(). Dies ist ein Skriptobjekt, kein serial, kein Inhaltstext oder ein Integer-Handle. Beim Öffnen oder Schreiben treten Pfad-/Zugriffsfehler auf.

## Verhalten

- Open() öffnet eine bestehende Datei zum Lesen von Anfang an. Create() erstellt eine Datei zum Schreiben oder setzt den vorherigen Inhalt vollständig zurück; das ist nicht append. Wiederholtes Open/Create schließt zunächst den vorherigen Modus.
- WriteLn(value) schreibt die Zeichenfolgendarstellung des Werts und eine neue Zeile und leert dann den Puffer. Die Methode gibt Unit zurück. Ohne den Modus verursacht Create einen Fehler, anstatt den Datensatz stillschweigend zu verlieren.
- ReadNumber() liest die nächste Zeile und gibt Integer zurück. Eine nicht numerische Zeichenfolge, eine leere Zeichenfolge, ein Überlauf oder ein Dateiende ergibt 0. Für diese Methode gibt es keine separate Funktion EOF; Verwenden Sie eine bekannte Anzahl von Datensätzen.
- Open/Create/Close geben Unit zurück. Close gibt die Datei frei; wiederholtes Close ist sicher. Schließen Sie die Datei explizit, wenn Sie fertig sind. Das Öffnen des Skripts im IDE-Editor erfolgt über die separaten Schaltflächen File/Open und nicht über dieses Objekt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Die Erstellung von File und die anschließenden Operationen der Beispiele werden analysiert. File(path) erstellt ein privates Handle. Open, Create und Close sind separate Aufrufe von Methoden für dieses Objekt.

#### 1. File

Erstellt ein Objekt zum zeilenweisen Lesen von Ganzzahlen und zum Schreiben in eine lokale Datei. Der Aufruf File selbst öffnet die Datei nicht. Open() öffnet eine bestehende Datei zum Lesen von Anfang an. Create() erstellt eine Datei zum Schreiben oder setzt den vorherigen Inhalt vollständig zurück; das ist nicht append. Wiederholtes Open/Create schließt zunächst den vorherigen Modus. WriteLn(value) schreibt die Zeichenfolgendarstellung des Werts und eine neue Zeile und leert dann den Puffer. Die Methode gibt Unit zurück. Ohne Modus verursacht Create einen Fehler, anstatt den Datensatz stillschweigend zu verlieren. ReadNumber() liest die nächste Zeile und gibt Integer zurück. Eine nicht numerische Zeichenfolge, eine leere Zeichenfolge, ein Überlauf oder ein Dateiende ergibt 0. Diese Methode hat kein separates Zeichen EOF; Verwenden Sie eine bekannte Anzahl von Datensätzen. Open/Create/Close Rückgabe Unit. Close gibt die Datei frei; wiederholen Close ist sicher. Schließen Sie die Datei explizit, wenn Sie fertig sind. Das Öffnen des Skripts im IDE-Editor erfolgt über die separaten Schaltflächen File/Open und nicht über dieses Objekt.

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `File`.

#### 2. Create

Die `Create`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; Funktion `Create`.

#### 3. Create

Die `Create`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; Funktion `Create`.

#### 4. Open

Die `Open`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; Funktion `Open`.

#### 5. Close

Die `Close`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Close()
        {
            try
            {
                // Dispose the wrappers before the underlying stream: a writer
                // still needs its stream to flush when changing access mode.
                writer?.Dispose();
                reader?.Dispose();
            }
            finally
            {
                stream?.Dispose();
                stream = null;
                reader = null;
                writer = null;
            }
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; Funktion `Close`.

Ergebnis des externen Befehls: Object mit den Methoden Open(), Create(), Close(), WriteLn(value), ReadNumber(). Dies ist ein Skriptobjekt, kein serial, kein Inhaltstext oder ein Integer-Handle. Beim Öffnen oder Schreiben treten Pfad-/Zugriffsfehler auf.


## Beispiele

### Erstellen Sie eine Datei mit zwei Zahlenfolgen

```vb
# Erstellen Sie eine Datei mit zwei Zahlenfolgen
#
# Erstellt ein Objekt zum zeilenweisen Lesen von Ganzzahlen und zum Schreiben in eine lokale
# Datei. Der Aufruf File selbst öffnet die Datei nicht.
#
# Object mit den Methoden Open(), Create(), Close(), WriteLn(value), ReadNumber(). Dies ist ein
# Skriptobjekt, kein serial, kein Inhaltstext oder ein Integer-Handle. Beim Öffnen oder
# Schreiben treten Pfad-/Zugriffsfehler auf.

SUB Main()
    # fileName ist ein relativer ungefährer Pfad. Create überschreibt diese Datei vollständig;
    # Wählen Sie einen Namen aus, der nicht die erforderlichen Daten enthält.
    # Zwei WriteLn erzeugen die Zeichenfolgen 50 und 350. Diese Methoden geben nicht die Anzahl der
    # geschriebenen Zeilen zurück. Close wird beendet.

    # fileName ist ein relativer ungefährer Pfad. Create überschreibt diese Datei vollständig; Wählen Sie einen Namen aus, der nicht die erforderlichen Daten enthält.
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- fileName ist ein relativer ungefährer Pfad. Create überschreibt diese Datei vollständig; Wählen Sie einen Namen aus, der nicht die erforderlichen Daten enthält.
- Zwei WriteLn erzeugen die Zeichenfolgen 50 und 350. Diese Methoden geben nicht die Anzahl der geschriebenen Zeilen zurück. Close wird beendet.

### Lesen Sie die berühmten zwei Zeilen

```vb
# Lesen Sie die berühmten zwei Zeilen
#
# Erstellt ein Objekt zum zeilenweisen Lesen von Ganzzahlen und zum Schreiben in eine lokale
# Datei. Der Aufruf File selbst öffnet die Datei nicht.
#
# Object mit den Methoden Open(), Create(), Close(), WriteLn(value), ReadNumber(). Dies ist ein
# Skriptobjekt, kein serial, kein Inhaltstext oder ein Integer-Handle. Beim Öffnen oder
# Schreiben treten Pfad-/Zugriffsfehler auf.

SUB Main()
    # Vor der Ausführung muss die Datei wie im vorherigen Beispiel zwei numerische Zeichenfolgen
    # enthalten.
    # ReadNumber gibt der Reihe nach die Nummer jeder Zeile zurück. 0 beweist keinen Erfolg: Es
    # bedeutet auch EOF oder eine ungültige Zeichenfolge.

    # Vor der Ausführung muss die Datei wie im vorherigen Beispiel zwei numerische Zeichenfolgen enthalten.
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Vor der Ausführung muss die Datei wie im vorherigen Beispiel zwei numerische Zeichenfolgen enthalten.
- ReadNumber gibt der Reihe nach die Nummer jeder Zeile zurück. 0 beweist keinen Erfolg: Es bedeutet auch EOF oder eine ungültige Zeichenfolge.

### Wechseln Sie vom Schreiben zum Lesen desselben Objekts

```vb
# Wechseln Sie vom Schreiben zum Lesen desselben Objekts
#
# Erstellt ein Objekt zum zeilenweisen Lesen von Ganzzahlen und zum Schreiben in eine lokale
# Datei. Der Aufruf File selbst öffnet die Datei nicht.
#
# Object mit den Methoden Open(), Create(), Close(), WriteLn(value), ReadNumber(). Dies ist ein
# Skriptobjekt, kein serial, kein Inhaltstext oder ein Integer-Handle. Beim Öffnen oder
# Schreiben treten Pfad-/Zugriffsfehler auf.

SUB Main()
    # Create überschreibt eine separate Beispieldatei, WriteLn überschreibt 7.
    # Open schließt den Schreibmodus und öffnet den Lesemodus von Anfang an. value empfängt 7. Es
    # ist nicht erforderlich, ein zweites File-Objekt für denselben Pfad zu erstellen.

    # Create überschreibt eine separate Beispieldatei, WriteLn überschreibt 7.
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Create überschreibt eine separate Beispieldatei, WriteLn überschreibt 7.
- Open schließt den Schreibmodus und öffnet den Lesemodus von Anfang an. value empfängt 7. Es ist nicht erforderlich, ein zweites File-Objekt für denselben Pfad zu erstellen.

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
