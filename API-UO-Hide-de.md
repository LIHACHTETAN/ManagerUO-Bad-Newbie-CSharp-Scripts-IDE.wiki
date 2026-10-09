# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt einen geladenen Gegenstand oder ein anderes Zeichen vom ClassicUO-Bildschirm. Hilft störende Objekte zu entfernen; Funktioniert mit Gegenständen in Containern und Handel, ausgestatteten Gegenständen auf paperdoll und in seinen kleinen Ausrüstungsslots.

## Genaue Syntax

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## Parameter

- `serial` — Numerisch serial oder dessen hex/Dezimalzeichenfolge. Das ist nicht type. Für ein benanntes Objekt erhalten Sie zunächst die numerische Zeichenfolge über GetSerial(name). Ohne Argument erscheint ein lokales Ziel.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

## Verhalten

- Hide() öffnet eine lokale Sicht und gibt die Kontrolle sofort an das Skript zurück. Klicken Sie auf den Gegenstand auf paperdoll, einen Gegenstand in einem offenen Behälter oder einen Gegenstand in der Welt. Escape bricht die Auswahl ab.
- Hide(serial) wirkt sofort auf ein bekanntes geladenes Objekt. Übergeben Sie serial eines bestimmten Stapels/Elements anstelle von graphic/type. Der ausgewählte Stapel wird unabhängig von Amount vollständig ausgeblendet.
- Der Artikel bleibt im Container: Menge, Eigentümer, Inhalt und Serverstatus ändern sich nicht. FindType/GetContent kann es immer noch finden. Das Verstecken ist kein Suchfilter, Übertrag, Löschung, Hiding-Fähigkeit oder Server-Unsichtbarkeit.
- Der normale Container, das Handelsfenster und das Beutegitter zeichnen den versteckten Gegenstand nicht und akzeptieren keine Klicks/Ziehungen darauf. Das Flag bleibt bestehen, wenn das Fenster neu erstellt und erneut geöffnet wird, während dasselbe geladene Objekt verwendet wird.
- Der ausgerüstete Gegenstand verschwindet aus paperdoll, aus dem kleinen Slot und aus dem Charakterbild. Es bleibt ausgerüstet: Die Ebene, die Panzerung und der Status auf dem Server ändern sich nicht. Das versteckte Gewand überlappt nicht mehr die Unterwäsche. Das Charakterbild im Manager wird mit demselben Flag aktualisiert; Die Liste der tatsächlichen Geräte bleibt verfügbar.
- Hide verbirgt seinen eigenen Charakter, sein Land und seine Statik nicht. Der nicht vorhandene serial gibt eine Meldung aus. Durch das Ausblenden der Tasche selbst wird weder das bereits geöffnete Inhaltsfenster geschlossen, noch werden alle darin enthaltenen Artikel automatisch ausgeblendet.
- Im aktuellen API gibt es keinen separaten Befehl Unhide. Das Ausblenden gehört zur geladenen Objektinstanz: Wenn Sie sie aus der Client-Welt entfernen und erneut laden (z. B. beim erneuten Verbinden), wird das Flag zurückgesetzt. Das einfache Schließen/Öffnen einer Truhe ist keine garantierte Möglichkeit, einen Artikel zurückzugeben.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. Hide

Ruft RequestInteractiveHideTarget ohne Argument auf; mit serial ruft ClientHide auf.

Gibt Unit zurück. Der Befehl ruft nicht den Skill Hiding auf.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

Überprüft im Spielthread die Existenz des Objekts und das Verbot von self.

Setzt IsLocallyHiddenByScript; das Objekt verbleibt in World.Items/World.Mobiles.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

Erstellt ein lokales Fadenkreuz mit einem Auswahlhandler.

Nach der Auswahl wird das Objekt überprüft und das gleiche Flag gesetzt. Der Aufruf selbst blockiert das Skript nicht.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

Das Containerfenster liest bei der Prüfung auf einen Maustreffer die Flagge des aktuellen Objekts.

Das ausgeblendete Element ist nicht ausgewählt. Einzelne Handler lehnen auch spätes double-click und Capture ab.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

Überprüft, ob lokale Ausblendungen vorliegen, bevor Zeichenbefehle generiert werden.

Wenn ausgeblendet, wird false zurückgegeben. World Clipping AllowedToDraw wird nicht als Containerfilter verwendet.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

Der Beuteraster-Gegenstand prüft, ob die gleiche Flagge vorhanden ist und ob der Gegenstand vorhanden ist.

Ein ausgeblendetes oder gelöschtes Objekt akzeptiert keine Klicks; AddToRenderLists verwendet dieselbe Prüfung für das Rendern.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

Setzt ein lokales Flag und fordert eine Aktualisierung auf paperdoll des Besitzers des ausgerüsteten Gegenstands an.

Das ausgeblendete Element wird nicht mehr mit der Maus ausgewählt. Gerätedaten und der Server ändern sich nicht.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

Das Bild des ausgerüsteten Gegenstands überprüft eine lokale Flagge, bevor es mit der Maus gezeichnet und bedient wird.

Das ausgeblendete Element wird nicht gezeichnet, ausgewählt oder gezogen; Der kleine Schlitz verwendet den gleichen Scheck.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

Bestimmt, welche Kleidung die unteren Schichten überlappt.

Ein lokal verborgenes Element gilt nicht als verdeckend. FindItemByLayer gibt weiterhin die tatsächlich ausgerüstete Ausrüstung zurück.

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows führt keine separate veraltete Liste versteckter serial. Das Flag wird bei jedem Zugriff vom Objekt gelesen.


## Beispiele

### Verstecke einen Gegenstand in einer offenen Truhe

```vb
# Verstecke einen Gegenstand in einer offenen Truhe
#
# Entfernt einen geladenen Gegenstand oder ein anderes Zeichen vom ClassicUO-Bildschirm. Hilft, Unordnung zu beseitigen
# Objekt; Funktioniert mit Gegenständen in Containern und Handel, ausgestatteten Gegenständen auf paperdoll und in
# seine kleinen Ausrüstungsplätze.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # Es gibt keine Parameter. Nach dem Klicken verschwindet nur das ausgewählte Element; Inhalt der Truhe auf dem Server
    # ändert sich nicht.

    # Öffne die Truhe und ziele dann auf einen Stapel, der im Weg ist.
    # Der Aufruf wartet nicht auf einen Klick: Die folgenden Zeilen werden sofort ausgeführt.
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter. Nach dem Klicken verschwindet nur das ausgewählte Element. Der Inhalt der Truhe auf dem Server ändert sich nicht.

### Verstecke einen gefundenen Stapel in einem Rucksack

```vb
# Verstecke einen gefundenen Stapel in einem Rucksack
#
# Entfernt einen geladenen Gegenstand oder ein anderes Zeichen vom ClassicUO-Bildschirm. Hilft, Unordnung zu beseitigen
# Objekt; Funktioniert mit Gegenständen in Containern und Handel, ausgestatteten Gegenständen auf paperdoll und in
# seine kleinen Ausrüstungsplätze.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # Hide erhält ID des Suchergebnisses, nicht 0x0EED. Liegt kein Ergebnis vor, wird der Aufruf nicht ausgeführt.
    # Unit von Hide kann nicht mit true/false verglichen werden.

    # 0x0EED - graphic Gold; -1 – jede Farbe; backpack – Suchbereich.
    # FindType gibt serial als Zeichenfolge zurück; Eine leere Zeichenfolge bedeutet „nicht gefunden“.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # Dies ist eine lokale Anzeige: Die Goldmenge hat sich nicht verringert.
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Hide erhält ID des Suchergebnisses, nicht 0x0EED. Liegt kein Ergebnis vor, wird der Aufruf nicht ausgeführt. Unit von Hide kann nicht mit true/false verglichen werden.

### Verstecken Sie ein bestimmtes Element vor einem gespeicherten Objekt

```vb
# Verstecken Sie ein bestimmtes Element vor einem gespeicherten Objekt
#
# Entfernt einen geladenen Gegenstand oder ein anderes Zeichen vom ClassicUO-Bildschirm. Hilft, Unordnung zu beseitigen
# Objekt; Funktioniert mit Gegenständen in Containern und Handel, ausgestatteten Gegenständen auf paperdoll und in
# seine kleinen Ausrüstungsplätze.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # Das benannte Objekt wird zunächst über GetSerial aufgelöst. Das Überprüfen von Exists bedeutet die Anwesenheit in
    # Erinnerung statt erfolgreiches Verstecken oder Übertragbarkeit.

    # Speichern Sie das Objekt vor dem Start unter den Namen decoration bis AddObject.
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial ergibt die numerische Zeichenfolge hex. Hide akzeptiert es als serial.
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das benannte Objekt wird zunächst über GetSerial aufgelöst. Das Überprüfen von Exists bedeutet, dass es im Speicher vorhanden ist, nicht erfolgreich ausgeblendet wurde oder für die Migration verfügbar ist.

### Nehmen Sie das Gewand vom Bild ab und lassen Sie es an

```vb
# Nehmen Sie das Gewand vom Bild ab und lassen Sie es an
#
# Entfernt einen geladenen Gegenstand oder ein anderes Zeichen vom ClassicUO-Bildschirm. Hilft, Unordnung zu beseitigen
# Objekt; Funktioniert mit Gegenständen in Containern und Handel, ausgestatteten Gegenständen auf paperdoll und in
# seine kleinen Ausrüstungsplätze.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # 22 ist die Layer-Nummer, nicht serial oder type. Zuerst bekommt ObjAtLayer serial, dann versteckt sich Hide
    # Bild von genau diesem Ding. Eine Entnahme und Weitergabe der Sache erfolgt nicht; Wiedereröffnung
    # paperdoll bricht das Ausblenden nicht ab.

    # 22 (0x16) – Layer Robe für deinen Charakter.
    # ObjAtLayer gibt serial des ausgerüsteten Gegenstands oder 0 zurück, wenn die Ebene leer ist.
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide empfängt ID-Dinge. Der Charakter selbst und seine Ausrüstung ändern sich auf dem Server nicht.
    UO.Hide(robe)
    # Auf paperdoll könnt ihr nun die Unterwäsche sehen. Die Robe verbleibt in der Schicht 22.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 22 ist die Layer-Nummer, nicht serial oder type. Zuerst empfängt ObjAtLayer serial, dann verbirgt Hide das Bild dieser bestimmten Sache. Eine Entnahme und Weitergabe der Sache erfolgt nicht; Beim erneuten Öffnen von paperdoll wird es nicht wieder eingeblendet.

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
