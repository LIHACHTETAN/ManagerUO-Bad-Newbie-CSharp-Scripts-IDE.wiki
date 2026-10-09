# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Versteckt durch serial einen geladenen Gegenstand oder einen anderen Charakter nur in der ClassicUO-Anzeige, einschließlich Containern, paperdoll und ausgerüsteten Gegenständen.

## Genaue Syntax

```text
UO.ClientHide(ObjID:Any) -> Any
```

## Parameter

- `ObjID` — Serial des spezifischen geladenen Objekts: Integer oder hex/Dezimalzeichenfolge. Dies ist nicht graphic/type. Verwenden Sie als gespeicherten Namen GetSerial(name). Der Parameter ist erforderlich; der Anblick erscheint nicht.

## Rückgabewert

Integer 1 nach dem Senden des Befehls bridge. Das historische Ergebnis bestätigt nicht das Vorhandensein des Objekts: Selbst für ein unbekanntes serial oder self gibt bridge einen Fehler aus und runtime gibt 1 zurück. Verwenden Sie diesen Wert nicht als Test für das erfolgreiche Ausblenden. In den Kompatibilitätsmetadaten ist Any aufgeführt.

## Verhalten

- Es ist genau ein Argument erforderlich. Für die Mausauswahl verwenden Sie UO.Hide().
- Hide(serial) wirkt sofort auf ein bekanntes geladenes Objekt. Übergeben Sie serial eines bestimmten Stapels/Elements anstelle von graphic/type. Der ausgewählte Stapel wird unabhängig von Amount vollständig ausgeblendet.
- Der Artikel bleibt im Container: Menge, Eigentümer, Inhalt und Serverstatus ändern sich nicht. FindType/GetContent kann es immer noch finden. Das Verstecken ist kein Suchfilter, Übertrag, Löschung, Hiding-Fähigkeit oder Server-Unsichtbarkeit.
- Der normale Container, das Handelsfenster und das Beutegitter zeichnen den versteckten Gegenstand nicht und akzeptieren keine Klicks/Ziehungen darauf. Das Flag bleibt bestehen, wenn das Fenster neu erstellt und erneut geöffnet wird, während dasselbe geladene Objekt verwendet wird.
- Der ausgerüstete Gegenstand verschwindet aus paperdoll, aus dem kleinen Slot und aus dem Charakterbild. Es bleibt ausgerüstet: Die Ebene, die Panzerung und der Status auf dem Server ändern sich nicht. Das versteckte Gewand überlappt nicht mehr die Unterwäsche. Das Charakterbild im Manager wird mit demselben Flag aktualisiert; Die Liste der tatsächlichen Geräte bleibt verfügbar.
- Hide verbirgt seinen eigenen Charakter, sein Land und seine Statik nicht. Der nicht vorhandene serial gibt eine Meldung aus. Durch das Ausblenden der Tasche selbst wird weder das bereits geöffnete Inhaltsfenster geschlossen, noch werden alle darin enthaltenen Artikel automatisch ausgeblendet.
- Im aktuellen API gibt es keinen separaten Befehl Unhide. Das Ausblenden gehört zur geladenen Objektinstanz: Wenn Sie sie aus der Client-Welt entfernen und erneut laden (z. B. beim erneuten Verbinden), wird das Flag zurückgesetzt. Das einfache Schließen/Öffnen einer Truhe ist keine garantierte Möglichkeit, einen Artikel zurückzugeben.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Der Zweig clienthide konvertiert ObjID und ruft bridge.ClientHide auf.

Nach der Übertragung der Anfrage wird unabhängig vom Fehler von bridge Integer 1 zurückgegeben. Dies ist keine Bestätigung einer Vertuschung.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

Überprüft das geladene Objekt und verbietet das Verstecken des eigenen Charakters.

Setzt ein lokales Flag für ein passendes Objekt; Die Artikeldaten verbleiben in der Welt des Kunden.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

Überprüft die Flagge, wenn ein Element mit der Maus ausgewählt wird.

Das versteckte Element fängt keine Klicks innerhalb des Containers ab.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

Liest die Markierung, bevor das Element gezeichnet wird.

Das ausgeblendete Element wird den Zeichenbefehlen nicht hinzugefügt.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

Die beobachtete Aktion ist dieselbe wie bei Hide(serial), aber der Rückgabewertvertrag ist unterschiedlich: Hide gibt Unit zurück, ClientHide gibt Integer 1 nach dem Senden der Anfrage zurück.


## Beispiele

### Artikel nach bekannten ID ausblenden

```vb
# Artikel nach bekannten ID ausblenden
#
# Versteckt durch serial einen geladenen Gegenstand oder einen anderen Charakter nur in der
# ClassicUO-Anzeige, einschließlich Containern, paperdoll und ausgerüsteten Gegenständen.
#
# Integer 1 nach dem Senden des Befehls bridge. Das historische Ergebnis bestätigt nicht das
# Vorhandensein des Objekts: Selbst für ein unbekanntes serial oder self gibt bridge einen
# Fehler aus und runtime gibt 1 zurück. Verwenden Sie diesen Wert nicht als Test für das
# erfolgreiche Ausblenden. In den Kompatibilitätsmetadaten ist Any aufgeführt.

SUB Main()
    # ObjID ist ein spezifischer Gegenstand, nicht sein type. Es verschwindet von der Anzeige und
    # verbleibt in seinem Behälter.

    # Ersetzen Sie 0x40001234 durch den tatsächlichen serial des geladenen Elements.
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID ist ein spezifischer Gegenstand, nicht sein type. Es verschwindet von der Anzeige und verbleibt in seinem Behälter.

### Gefundenen Stapel ausblenden

```vb
# Gefundenen Stapel ausblenden
#
# Versteckt durch serial einen geladenen Gegenstand oder einen anderen Charakter nur in der
# ClassicUO-Anzeige, einschließlich Containern, paperdoll und ausgerüsteten Gegenständen.
#
# Integer 1 nach dem Senden des Befehls bridge. Das historische Ergebnis bestätigt nicht das
# Vorhandensein des Objekts: Selbst für ein unbekanntes serial oder self gibt bridge einen
# Fehler aus und runtime gibt 1 zurück. Verwenden Sie diesen Wert nicht als Test für das
# erfolgreiche Ausblenden. In den Kompatibilitätsmetadaten ist Any aufgeführt.

SUB Main()
    # FindType sucht nach graphic 0x0EED einer beliebigen Farbe in backpack. Der zurückgegebene
    # serial wird an ClientHide übertragen; Der gesamte Stapel ist vollständig ausgeblendet.

    # FindType sucht nach graphic 0x0EED einer beliebigen Farbe in backpack. Der zurückgegebene serial wird an ClientHide übertragen; Der gesamte Stapel ist vollständig ausgeblendet.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindType sucht nach graphic 0x0EED einer beliebigen Farbe in backpack. Der zurückgegebene serial wird an ClientHide übertragen; Der gesamte Stapel ist vollständig ausgeblendet.

### Benanntes Objekt verwenden

```vb
# Benanntes Objekt verwenden
#
# Versteckt durch serial einen geladenen Gegenstand oder einen anderen Charakter nur in der
# ClassicUO-Anzeige, einschließlich Containern, paperdoll und ausgerüsteten Gegenständen.
#
# Integer 1 nach dem Senden des Befehls bridge. Das historische Ergebnis bestätigt nicht das
# Vorhandensein des Objekts: Selbst für ein unbekanntes serial oder self gibt bridge einen
# Fehler aus und runtime gibt 1 zurück. Verwenden Sie diesen Wert nicht als Test für das
# erfolgreiche Ausblenden. In den Kompatibilitätsmetadaten ist Any aufgeführt.

SUB Main()
    # GetSerial löst den zuvor gespeicherten Namen decoration auf. Der Artikel muss zunächst geladen
    # werden, beispielsweise durch Öffnen seines Behälters.

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # Wir prüfen nicht ClientHide(...) = 1: Dies ist keine Bestätigung der Aktion.
        UO.ClientHide(item)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetSerial löst den zuvor gespeicherten Namen decoration auf. Der Artikel muss zunächst geladen werden, beispielsweise durch Öffnen seines Behälters.

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
