# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest kurze Informationen über den laufenden Client.

## Genaue Syntax

```text
UO.ClientInfo() -> Array
```

## Parameter

Keine Parameter.

## Rückgabewert

Array von drei String: [0] – Produktname, [1] – Version des laufenden Clients, [2] – Client-Verzeichnis. Die Indizes beginnen mit 0. Dies ist weder die Zeichenfolge JSON noch ein Wörterbuch.

## Verhalten

- Die Daten werden von RuntimeProductName, RuntimeProductVersion und ClientPath gelesen. Der Befehl ändert nichts und sendet nichts an den Server.
- Verwenden Sie GetArrayLength vor der Indizierung in einer allgemeinen Hilfsfunktion. Verwechseln Sie Client-Informationen nicht mit Charakterstatistiken oder Serverversionen.
- Liest Informationen über den aktuellen Client ClassicUO.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest drei Eigenschaften von bridge in der angegebenen Reihenfolge.

Erstellt ein neues Array mit drei Zeichenfolgen InjectionValue.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Die Funktion listet keine installierten Plugins, Computerhardware oder verfügbaren Skripte auf.


## Beispiele

### Lesen Sie alle drei Felder

```vb
# Lesen Sie alle drei Felder
#
# Liest kurze Informationen über den laufenden Client.
#
# Array von drei String: [0] – Produktname, [1] – Version des laufenden Clients, [2] –
# Client-Verzeichnis. Die Indizes beginnen mit 0. Dies ist weder die Zeichenfolge JSON noch ein
# Wörterbuch.

SUB Main()
    # 0 – Produkt, 1 – Version, 2 – Katalog. Der Versionswert wird beim Start übernommen; im
    # Beispiel ist es nicht behoben.

    # 0 – Produkt, 1 – Version, 2 – Katalog. Der Versionswert wird beim Start übernommen; im Beispiel ist es nicht behoben.
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 – Produkt, 1 – Version, 2 – Katalog. Der Versionswert wird beim Start übernommen; im Beispiel ist es nicht behoben.

### Schleife durch das Array

```vb
# Schleife durch das Array
#
# Liest kurze Informationen über den laufenden Client.
#
# Array von drei String: [0] – Produktname, [1] – Version des laufenden Clients, [2] –
# Client-Verzeichnis. Die Indizes beginnen mit 0. Dies ist weder die Zeichenfolge JSON noch ein
# Wörterbuch.

SUB Main()
    # GetArrayLength gibt die Anzahl der Felder zurück. Der letzte gültige Index ist gleich der
    # Länge minus 1.

    # GetArrayLength gibt die Anzahl der Felder zurück. Der letzte gültige Index ist gleich der Länge minus 1.
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetArrayLength gibt die Anzahl der Felder zurück. Der letzte gültige Index ist gleich der Länge minus 1.

### Vollständige Funktion zum Einholen der Kundensignatur

```vb
# Vollständige Funktion zum Einholen der Kundensignatur
#
# Liest kurze Informationen über den laufenden Client.
#
# Array von drei String: [0] – Produktname, [1] – Version des laufenden Clients, [2] –
# Client-Verzeichnis. Die Indizes beginnen mit 0. Dies ist weder die Zeichenfolge JSON noch ein
# Wörterbuch.

SUB Main()
    # ClientCaption gibt eine Zeichenfolge mit Titel und Version zurück. Das ursprüngliche Array
    # wird nicht verändert.

    # ClientCaption gibt eine Zeichenfolge mit Titel und Version zurück. Das ursprüngliche Array wird nicht verändert.
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- ClientCaption gibt eine Zeichenfolge mit Titel und Version zurück. Das ursprüngliche Array wird nicht verändert.

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
