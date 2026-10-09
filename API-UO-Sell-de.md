# UO.Sell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt, aktualisiert oder löscht eine automatische Verkaufsregel in der Hauptliste Default des aktuellen Profils Bad Newbie. Der Befehl konfiguriert die zukünftige Verarbeitung des NPC-Verkäuferangebots; Sie selbst spricht buy/sell nicht aus, öffnet den Laden nicht und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Store-Einträge](Shop-Lists).

## Genaue Syntax

```text
UO.Sell(type:Any) -> Unit
UO.Sell(type:Any, color:Any) -> Unit
UO.Sell(type:Any, color:Any, quantity:Any) -> Unit
```

## Parameter

- `type` — Graphic Produkt 0..65535: zum Beispiel 0x0F7A - Black Pearl, 0x0F51 - Dolch. Dies ist kein serial-Anbieter/Artikel oder ein body-Charakter. Eine negative Zahl oder eine Zahl größer als 65535 wird abgelehnt. Hier ist 0xFFFF ein spezifischer graphic, nicht eine Maske aller Produkte.
- `color` — Hue des Produkts: negative Zahl oder 0xFFFF – beliebig; 0 – nur unlackierte Artikel. Für genaues hue verwenden Sie 0..65534. Verwenden Sie keine Farben außerhalb dieses Bereichs: Ein positiver Wert wird in ushort umgewandelt. Standard -1.
- `quantity` — Die Anzahl der Wareneinheiten pro eingegangenem Ladenangebot, nicht die Anzahl der Stapel und nicht das gewünschte Guthaben im Rucksack. Das Positive ist auf 65535 beschränkt. 0/negativ entfernt die Übereinstimmungsregel type+color aus Default; es ist nicht „die ganze Menge“. Standard 1.

## Rückgabewert

Unit – kein Wert. Rufen Sie als separate Leitung an, ohne VAR = result und ohne IF. Das Ende des Anrufs bedeutet das Ende der Einrichtung, nicht eine erfolgreiche Transaktion. Wenn kein Profil vorhanden ist oder graphic ungültig ist, wird die Regel nicht erstellt; Es gibt kein numerisches Ergebnis des Fehlers. Überprüfen Sie die tatsächliche Transaktion anhand des Inhalts des Rucksacks, des Goldes und der Serverantwort.

## Verhalten

- Sell akzeptiert die Argumente 1 bis 3; rechts fehlt color=-1, quantity=1.
- Der Regelschlüssel ist graphic und die Maske hue in Default. Der wiederholte Aufruf ersetzt die Menge und andere Felder dieser Regel; Es wird kein weiteres Limit zum vorherigen hinzugefügt. Ohne Preis/Name werden die bisherigen Einschränkungen für diese Felder aufgehoben.
- Neue/aktualisierte Regel Enabled=true. Der allgemeine Kauf-/Verkaufsschalter wird basierend auf dem Vorhandensein von Regeln eingestellt und das Profil wird gespeichert. Die deaktivierte Default-Liste selbst wird nicht automatisch aktiviert: Sowohl der allgemeine Modus als auch die Liste müssen in den Einstellungen aktiviert sein. Andere benannte Listen werden nicht geändert.
- Die Bearbeitung beginnt mit dem Eintreffen einer Warenliste. Das Limit wird insgesamt für die Zeilen ausgegeben, die einer Regel entsprechen. Für jede Position wird die erste passende aktivierte Regel verwendet. Durch die Wiedereröffnung des Geschäfts erhalten Sie ein neues Angebot und ein neues Limit, solange die Regel aktiv ist.
- Funktioniert in Full mit Bad Newbie; In Classic ist diese Automatisierung deaktiviert. Ersetzen Sie nicht den Namen NPC oder den Namen der gespeicherten Liste in den Parametern. [AutoBuyEx](API-UO-AutoBuyEx-de) fügt beim Kauf Preis-/Namensfilter hinzu; [ClearShopList](API-UO-ClearShopList-de) setzt beide Automatisierungen vollständig zurück.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

Liest Positionsargumente und übergibt sie an SetAutoBuyRule oder SetAutoSellRule.

Das Skript gibt Unit zurück; Sprache und Vorfreude werden nicht hervorgerufen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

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

### Erlauben Sie den Verkauf eines Dolches

```vb
SUB Main()
    # Überprüfen Sie das Produkt vor dem Einschalten: Die Regel wird im Profil gespeichert.
    UO.Sell(0x0F51)
    # Öffnen Sie nun Sell von NPC, der diesen Artikel kauft.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x0F51 – graphic Dolch, beliebig hue, 1 – einer pro Angebot. Das Team wählt keinen bestimmten serial aus und testet nicht die Nützlichkeit/den Wert des Artikels. Wählen Sie den genauen type/color Ihres Artikels aus.

### Verkaufe nur Roben einer bestimmten Farbe

```vb
SUB Main()
    # Graphic-Roben, genau hue 0x0044, bis zu 5-Einheiten pro Angebot.
    UO.Sell(0x1F03, 0x0044, 5)
    # Öffnen Sie Sell; Die Robe eines anderen hue entspricht nicht dieser Regel.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x1F03 ist ein Beispiel für ein Standard-graphic-Gewand, 0x0044 ist ein Beispiel für hue. Ersetzen Sie beides durch Ihr Produkt. 5 – Einheiten, nicht Preis; Die Mindestpreis- und Namensparameter Sell/AutoSell werden nicht akzeptiert. Der Server muss den Artikel in das Verkaufsangebot aufnehmen.

### Deaktivieren Sie zwei Arten von Verkäufen, bevor Sie zu NPC gehen

```vb
SUB RemoveSaleRule(itemType, hue)
    # Eine Zählung von Null entfernt genau die übereinstimmende Regel.
    UO.Sell(itemType, hue, 0)
END SUB

SUB Main()
    RemoveSaleRule(0x0F51, -1)     # Dolche aller Art hue.
    RemoveSaleRule(0x1F03, 0x0044) # Nur die angegebene Farbe der Robe.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Prozedurname ist willkürlich; itemType und hue sind seine Parameter. Andere Regeln, Einkäufe und benutzerdefinierte benannte Listen bleiben erhalten. Wenn eine andere aktivierte Liste diese Artikel ebenfalls verkauft, deaktivieren Sie die entsprechende Regel darin über die Einstellungen.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Sell) · [en](API-UO-Sell-en) · [uk](API-UO-Sell-uk) · [de](API-UO-Sell-de) · [fr](API-UO-Sell-fr) · [it](API-UO-Sell-it) · [es](API-UO-Sell-es) · [zh-tw](API-UO-Sell-zh-tw) · [ja](API-UO-Sell-ja) · [ko](API-UO-Sell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
