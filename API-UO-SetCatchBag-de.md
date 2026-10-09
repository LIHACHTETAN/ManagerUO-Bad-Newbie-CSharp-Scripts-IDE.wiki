# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Legt einen Zielcontainer für nachfolgende Übertragungen über Grab fest, wenn in der Übertragung selbst kein anderer Container angegeben ist. Dies ist die Einstellung des aktuellen Basic runtime. Das Team holt nichts selbst ab und meldet sich nicht für die automatische Übergabe erhaltener Artikel an.

## Genaue Syntax

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## Parameter

- `container` — Serial-Container, sein gespeicherter Name, "backpack" oder "my". 0 bricht die Zuweisung ab. Ohne Argumente wird lastobject verwendet – das zuletzt angewendete Objekt, nicht zurückgesetzt. Wenn der Name nicht in positives serial aufgelöst wird, wird die Zuweisung entfernt. Die Installation selbst prüft nicht die Serververfügbarkeit und Eignung des Objekts für die Migration.

## Rückgabewert

Unit: Kein Rückgabewert. Sie können weder VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) verwenden noch die Zahl 1 als Bestätigung erwarten. Die eigentliche Bewegung wird durch einen separaten Befehl ausgeführt, beispielsweise Grab.

## Verhalten

- UO.SetCatchBag() und UO.SetReceivingContainer() haben unterschiedliche Formwerte ohne Argumente: Der erste übernimmt lastobject, der zweite setzt den Container zurück.
- Explizites Zurücksetzen: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() oder UO.SetCatchBag(0). Nach dem Zurücksetzen verwendet Grab seinen Rucksack ohne besonderen Zweck.
- Die Installation von serial bedeutet nicht, dass der Server die Platzierung des Elements dort zulässt. Bei der eigentlichen Übertragung werden Entfernung, Existenz und Verfügbarkeit geprüft.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Legt einen Zielcontainer für nachfolgende Übertragungen über Grab fest, wenn in der Übertragung selbst kein anderer Container angegeben ist. Dies ist die Einstellung des aktuellen Basic runtime. Das Team holt nichts selbst ab und meldet sich nicht für die automatische Übergabe erhaltener Artikel an.

Eingetragene Formulare:
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() und UO.SetReceivingContainer() haben unterschiedliche Formwerte ohne Argumente: Der erste übernimmt lastobject, der zweite setzt den Container zurück.

Getestetes Fragment C#:
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Unit: Kein Rückgabewert. Sie können weder VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) verwenden noch die Zahl 1 als Bestätigung erwarten. Die eigentliche Bewegung wird durch einen separaten Befehl ausgeführt, beispielsweise Grab.


## Beispiele

### Ordnen Sie Ihren Rucksack explizit zu

```vb
# Ordnen Sie Ihren Rucksack explizit zu
#
# Weist einen Zielcontainer für nachfolgende Übertragungen über Grab zu, wenn in der Übertragung selbst keine Übertragung erfolgt
# Es wird ein anderer Container angegeben. Dies ist die Einstellung des aktuellen Basic runtime. Das Team selbst erhebt nichts
# und abonniert nicht die automatische Übertragung der empfangenen Artikel.
#
# Unit: Kein Rückgabewert. Sie können VAR result = UO.SetCatchBag(...), IF nicht verwenden
# UO.SetCatchBag(...) oder warten Sie auf die Zahl 1 als Bestätigung. Echte Bewegung
# wird durch einen separaten Befehl ausgeführt, zum Beispiel Grab.

SUB Main()
    # Der einzelne Parameter container erhält den String "backpack". Runtime löst es in serial
    # Dein Rucksack.
    # Der Aufruf wird in eine separate Zeile ohne VAR result geschrieben, da er Unit zurückgibt. Nachricht Print
    # beschreibt die Einstellung und nicht die Bestätigung der Übertragung des Artikels.

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # Dann können Sie Grab anrufen, um die benötigten Artikel zu erhalten.
    # Diese Einstellung selbst verschiebt keine Elemente.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der einzelne Parameter container erhält den String "backpack". Runtime erlaubt es in serial seines Rucksacks.
- Der Aufruf wird in eine separate Zeile ohne VAR result geschrieben, da er Unit zurückgibt. Die Meldung Print beschreibt die Einstellung und bestätigt nicht die Übertragung des Artikels.

### Wählen Sie den zuletzt verwendeten Behälter aus

```vb
# Wählen Sie den zuletzt verwendeten Behälter aus
#
# Weist einen Zielcontainer für nachfolgende Übertragungen über Grab zu, wenn in der Übertragung selbst keine Übertragung erfolgt
# Es wird ein anderer Container angegeben. Dies ist die Einstellung des aktuellen Basic runtime. Das Team selbst erhebt nichts
# und abonniert nicht die automatische Übertragung der empfangenen Artikel.
#
# Unit: Kein Rückgabewert. Sie können VAR result = UO.SetCatchBag(...), IF nicht verwenden
# UO.SetCatchBag(...) oder warten Sie auf die Zahl 1 als Bestätigung. Echte Bewegung
# wird durch einen separaten Befehl ausgeführt, zum Beispiel Grab.

SUB Main()
    # Diese Überladung hat keine Parameter: intern lautet der Name lastobject.
    # Leere Klammern bedeuten kein Zurücksetzen. Wählen Sie vorab einen geeigneten Behälter mit einem regulären Doppel aus
    # Klicken Sie auf die Taschenverfügbarkeit für den tatsächlichen Transport, abhängig vom aktuellen Stand des Spiels.

    # Doppelklicken Sie vor dem Start auf die gewünschte Tasche im Spiel.
    # Der letzte verwendete Gegenstand sollte diese Tasche sein.
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # Nachfolgende Grabs verwenden diese Zuweisung.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Diese Überladung hat keine Parameter: intern lautet der Name lastobject.
- Leere Klammern bedeuten kein Zurücksetzen. Wählen Sie einfach per Doppelklick den passenden Container vorab aus. Die Verfügbarkeit von Taschen für den tatsächlichen Transport hängt vom aktuellen Stand des Spiels ab.

### Legen Sie ein bestimmtes serial fest und geben Sie dann die Standardzuweisung zurück

```vb
# Legen Sie ein bestimmtes serial fest und geben Sie dann die Standardzuweisung zurück
#
# Weist einen Zielcontainer für nachfolgende Übertragungen über Grab zu, wenn in der Übertragung selbst keine Übertragung erfolgt
# Es wird ein anderer Container angegeben. Dies ist die Einstellung des aktuellen Basic runtime. Das Team selbst erhebt nichts
# und abonniert nicht die automatische Übertragung der empfangenen Artikel.
#
# Unit: Kein Rückgabewert. Sie können VAR result = UO.SetCatchBag(...), IF nicht verwenden
# UO.SetCatchBag(...) oder warten Sie auf die Zahl 1 als Bestätigung. Echte Bewegung
# wird durch einen separaten Befehl ausgeführt, zum Beispiel Grab.

SUB Main()
    # Im ersten Aufruf enthält container=bag den hex-String serial. 0x40001234 – Beispiel, es ist erforderlich
    # durch Ihren eigenen Wert ersetzen.
    # Beim zweiten Aufruf wird die Zuweisung von container=0 aufgehoben. Das folgende Grab ohne expliziten Container
    # Benutze einen Rucksack.
    # Der Reset befindet sich nach dem vorgesehenen Carry-Block. Installation und Reset kehren nicht zurück
    # Ergebnis und verschieben Sie keine Objekte selbstständig.

    # Ersetzen Sie den ungefähren Wert serial durch serial Ihrer verfügbaren Tasche.
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # Hierhin gehen Ihre Übertragungsbefehle.
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Im ersten Aufruf enthält container=bag den hex-String serial. 0x40001234 ist ein Beispiel; Sie müssen es durch Ihren eigenen Wert ersetzen.
- Beim zweiten Aufruf wird die Zuweisung von container=0 aufgehoben. Die folgenden Grab ohne expliziten Container verwenden einen Rucksack.
- Der Reset befindet sich nach dem vorgesehenen Carry-Block. „Setzen“ und „Zurücksetzen“ geben kein Ergebnis zurück und verschieben keine Elemente von selbst.

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
