# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.

## Genaue Syntax

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## Parameter

- `delay` — Integer timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `delayValue` — Integer timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `menuCount` — Optionale Anzahl an Auftritten, mindestens 1; Standard 1. Dies ist nicht die Anzahl der Menüpunkte.
- `menuCountValue` — Optionale Anzahl an Auftritten, mindestens 1; Standard 1. Dies ist nicht die Anzahl der Menüpunkte.
- `blockMenu` — Eine optionale Zahl ungleich Null schließt menu, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `blockMenuValue` — Eine optionale Zahl ungleich Null schließt menu, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `menuName` — Optionaler genauer Titel, Groß-/Kleinschreibung beachten; leer erlaubt jedem.
- `menuNameValue` — Optionaler genauer Titel, Groß-/Kleinschreibung beachten; leer erlaubt jedem.
- `skillOrSerial` — Optionales letztes Argument: TriggerWaitAction kann zuerst den Skill namens oder das Objekt namens serial verwenden. Standardmäßig ist 0 keine Aktion.

## Rückgabewert

Integer Boolean: 1 – zumindest sind menuCount unterschiedliche Auftritte aufgefallen und der letzte hat den gewünschten Titel; 0 - timeout. Das vorhandene Menü kann sofort gezählt werden.

## Verhalten

- Nachdem TriggerWaitAction GetLastMenuIdentity liest; Der neue identity erhöht den Zähler. Ein leeres identity setzt den Speicher des vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.
- Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitingForMenu

Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.

Nachdem TriggerWaitAction GetLastMenuIdentity liest; Der neue identity erhöht den Zähler. Ein leeres identity setzt den Speicher des vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitingForMenu`.

#### 2. TriggerWaitAction

Nachdem TriggerWaitAction GetLastMenuIdentity liest; Der neue identity erhöht den Zähler. Ein leeres identity setzt den Speicher des vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.

Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.

Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.

Integer Boolean: 1 – zumindest sind menuCount unterschiedliche Auftritte aufgefallen und der letzte hat den gewünschten Titel; 0 - timeout. Das vorhandene Menü kann sofort gezählt werden.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLastMenuCaption`.

Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.
#
# Integer Boolean: 1 – mindestens menuCount verschiedene Erscheinungsbilder wurden bemerkt und das letzte hat das gewünschte
# Titel; 0 - timeout. Das vorhandene Menü kann sofort gezählt werden.

Sub Main()
    # Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.

    # Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.

### Explizite Option

```vb
# Explizite Option
#
# Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.
#
# Integer Boolean: 1 – mindestens menuCount verschiedene Erscheinungsbilder wurden bemerkt und das letzte hat das gewünschte
# Titel; 0 - timeout. Das vorhandene Menü kann sofort gezählt werden.

Sub Main()
    # Nachdem TriggerWaitAction GetLastMenuIdentity liest; Der neue identity erhöht den Zähler. Leer
    # identity setzt den Speicher des vorherigen zurück, sodass nach dem Schließen/erneuten Öffnen dasselbe Menü angezeigt werden kann
    # noch einmal zählen.

    # Nachdem TriggerWaitAction GetLastMenuIdentity liest; Der neue identity erhöht den Zähler. Ein leeres identity setzt den Speicher des vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Nachdem TriggerWaitAction GetLastMenuIdentity liest; Der neue identity erhöht den Zähler. Ein leeres identity setzt den Speicher des vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Die erforderliche Anzahl an Auftritten von server menu ist begrenzt.
#
# Integer Boolean: 1 – mindestens menuCount verschiedene Erscheinungsbilder wurden bemerkt und das letzte hat das gewünschte
# Titel; 0 - timeout. Das vorhandene Menü kann sofort gezählt werden.

Sub Main()
    # Die Grenze count wird nur mit einem neuen identity überprüft. Wenn es übereinstimmt, wird blockMenu geschlossen
    # menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.

    # Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Grenze count wird nur mit einem neuen identity überprüft. Wenn und übereinstimmt, schließt blockMenu menu. Zwischen den Prüfungen Wait bis 25 ms; Der Header wird von Ordinal überprüft, nicht von substring.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
