# UO.AutoBuyEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt, aktualisiert oder löscht eine automatische Kaufregel in der Hauptliste Default des aktuellen Profils Bad Newbie. Der Befehl konfiguriert die zukünftige Verarbeitung des NPC-Verkäuferangebots; Sie selbst spricht buy/sell nicht aus, öffnet den Laden nicht und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Store-Einträge](Shop-Lists).

## Genaue Syntax

```text
UO.AutoBuyEx(ItemType:Any, ItemColor:Any, Quantity:Any, Price:Any, Name:Any) -> Unit
```

## Parameter

- `ItemType` — Graphic Produkt 0..65535: zum Beispiel 0x0F7A - Black Pearl, 0x0F51 - Dolch. Dies ist kein serial-Anbieter/Artikel oder ein body-Charakter. Eine negative Zahl oder eine Zahl größer als 65535 wird abgelehnt. Hier ist 0xFFFF ein spezifischer graphic, nicht eine Maske aller Produkte.
- `ItemColor` — Hue des Produkts: negative Zahl oder 0xFFFF – beliebig; 0 – nur unlackierte Artikel. Für genaues hue verwenden Sie 0..65534. Verwenden Sie keine Farben außerhalb dieses Bereichs: Ein positiver Wert wird in ushort umgewandelt. Erforderlich.
- `Quantity` — Die Anzahl der Wareneinheiten pro eingegangenem Ladenangebot, nicht die Anzahl der Stapel und nicht das gewünschte Guthaben im Rucksack. Das Positive ist auf 65535 beschränkt. 0/negativ entfernt die Übereinstimmungsregel type+color aus Default; es ist nicht „die ganze Menge“. Erforderlich.
- `Price` — Maximaler Preis einer Einheit, nicht der gesamten Transaktion. 0/negativ – keine Preisobergrenze. Produkte, die teurer sind als der positive Grenzwert, werden durchgelassen. Der Preis wird auf dem Server nicht gehandelt oder geändert. Erforderlich.
- `Name` — Teilzeichenfolge des PRODUCT-Namens, Groß- und Kleinschreibung wird nicht beachtet; Randräume werden entfernt, leere Zeile – kein Filter. Dabei handelt es sich nicht um den Namen des Verkäufers oder des Angebots. Beispielsweise prüft "Black Pearl" den Text der Lagerposition, ob der Server genau einen solchen Namen gesendet hat. Erforderlich.

## Rückgabewert

Unit – kein Wert. Rufen Sie als separate Leitung an, ohne VAR = result und ohne IF. Das Ende des Anrufs bedeutet das Ende der Einrichtung, nicht eine erfolgreiche Transaktion. Wenn kein Profil vorhanden ist oder graphic ungültig ist, wird die Regel nicht erstellt; Es gibt kein numerisches Ergebnis des Fehlers. Überprüfen Sie die tatsächliche Transaktion anhand des Inhalts des Rucksacks, des Goldes und der Serverantwort.

## Verhalten

- Alle 5-Argumente sind erforderlich. Dies ist eine Regeleinstellung, keine Wartefunktion.
- Der Regelschlüssel ist graphic und die Maske hue in Default. Der wiederholte Aufruf ersetzt die Menge und andere Felder dieser Regel; Es wird kein weiteres Limit zum vorherigen hinzugefügt. Ohne Preis/Name werden die bisherigen Einschränkungen für diese Felder aufgehoben.
- Neue/aktualisierte Regel Enabled=true. Der allgemeine Kauf-/Verkaufsschalter wird basierend auf dem Vorhandensein von Regeln eingestellt und das Profil wird gespeichert. Die deaktivierte Default-Liste selbst wird nicht automatisch aktiviert: Sowohl der allgemeine Modus als auch die Liste müssen in den Einstellungen aktiviert sein. Andere benannte Listen werden nicht geändert.
- Die Bearbeitung beginnt mit dem Eintreffen einer Warenliste. Das Limit wird insgesamt für die Zeilen ausgegeben, die einer Regel entsprechen. Für jede Position wird die erste passende aktivierte Regel verwendet. Durch die Wiedereröffnung des Geschäfts erhalten Sie ein neues Angebot und ein neues Limit, solange die Regel aktiv ist.
- Funktioniert in Full mit Bad Newbie; In Classic ist diese Automatisierung deaktiviert. Ersetzen Sie nicht den Namen NPC oder den Namen der gespeicherten Liste in den Parametern. [AutoBuyEx](API-UO-AutoBuyEx-de) fügt beim Kauf Preis-/Namensfilter hinzu; [ClearShopList](API-UO-ClearShopList-de) setzt beide Automatisierungen vollständig zurück.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest Positionsargumente und übergibt sie an SetAutoBuyRule oder SetAutoSellRule.

Das Skript gibt Unit zurück; Sprache und Vorfreude werden nicht hervorgerufen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetAutoShopRule

Findet die passende Regel Default, aktualisiert/löscht sie und speichert das Profil.

Die Menge <=0 löscht, >0 umfasst die Regel.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

Später gleicht die von NPC empfangenen Zeichenfolgen den aktivierten Regeln mit dem Gesamtlimit pro Regel ab.

Wählt serial und die anzufordernde Menge aus; Das Ergebnis der Transaktion wird vom Server bestimmt.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

Die Einrichtung und die anschließende Transaktion sind verschiedene Phasen. Das folgende Skript wartet nicht auf das Dummy-Ergebnis Buy/Sell.


## Beispiele

### Bereiten Sie den Kauf einer Reagenzeinheit vor

```vb
SUB Main()
    # Standard type Black Pearl; Das Team hält die Regel ein.
    UO.AutoBuyEx(0x0F7A, -1, 1, 5, "")
    # Gehen Sie nun zu NPC und öffnen Sie Buy über sein Menü/Sprache.
    # Durch das Abschließen des Skripts wird die Regel nicht aus dem Profil entfernt.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0F7A – graphic-Reagenz, nicht ID NPC. Menge - 1; Farbe - beliebig. Preisobergrenze 5 pro Einheit. Das Skript selbst sagt nichts und öffnet den Store nicht. Die Regel gilt weiterhin für nachfolgende Sätze, bis Sie sie ändern/deaktivieren.

### Richten Sie einen Reagenzienvorrat für ein Shop-Angebot ein

```vb
SUB Main()
    # Exakt hue 0, insgesamt 20-Einheiten für geeignete Leitungen begrenzen.
    UO.AutoBuyEx(0x0F7A, 0, 20, 5, "Black Pearl")
    # Um zu handeln, öffnen Sie Buy; Dann überprüfen Sie das Gold und den Rucksack.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 20 – maximal in einer Antwort aus dem Laden, und nicht „Menge an 20 bringen“. 5 ist der Preis pro Einheit, "Black Pearl" ist ein Teilstring des Produktnamens. Wenn der Server das Reagenz anders aufruft, wechseln Sie den Filter oder übergeben Sie "". Mangel an Waren, Geld und Serverregeln bestimmen den Ausgang.

### Löschen Sie ausgewählte Regeln, ohne die verbleibenden Listen zurückzusetzen

```vb
SUB DisableReagentRule(itemType)
    # 0 – Löschen Sie die Regel dieses type mit einer Maske eines beliebigen hue.
    UO.AutoBuyEx(itemType, -1, 0, 0, "")
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Assistent akzeptiert graphic. Es werden nur die Regeln Default mit AnyHue gelöscht; die einzelnen Regeln hue=0 bleiben erhalten. Dadurch wird ein bereits an den Server gesendeter Deal nicht storniert. Um eine exakte Farbe zu entfernen, übergeben Sie denselben hue, mit dem Sie die Regel erstellt haben.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AutoBuyEx) · [en](API-UO-AutoBuyEx-en) · [uk](API-UO-AutoBuyEx-uk) · [de](API-UO-AutoBuyEx-de) · [fr](API-UO-AutoBuyEx-fr) · [it](API-UO-AutoBuyEx-it) · [es](API-UO-AutoBuyEx-es) · [zh-tw](API-UO-AutoBuyEx-zh-tw) · [ja](API-UO-AutoBuyEx-ja) · [ko](API-UO-AutoBuyEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
