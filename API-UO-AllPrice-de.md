# UO.AllPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage versendet. Der zweite Parameter filtert den TYPE des Artikels.

## Genaue Syntax

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```

## Parameter

- `price` — Der erste Parameter ist der Gesamtpreis für den gesamten freigelegten item/Stack, von 0 bis 2147483647. 125 bedeutet, dass der Preis 125 beträgt. 0 – eindeutig Nullpreis (kostenlos, wenn der Server dies zulässt), kein Herunterfahren. Ein negativer Wert schaltet den Modus aus; UO.AllPrice() ohne Argumente wird empfohlen.
- `type` — Der zweite optionale Parameter ist TYPE/Graphic von 0 bis 65535, eine Zahl oder eine hex-Zeichenfolge, zum Beispiel 0x0EED. 0 oder Abwesenheit – beliebige Typen. Serial des Elements und der Objektname stimmen nicht überein. Farbe wird nicht gefiltert.

## Rückgabewert

Unit: kein Wert. Activate AllPrice meldet Einschalten. Die Zeile sent price meldet die gesendete Antwort, nicht die Annahme des vom Server bestätigten Preises.

## Verhalten

- Formen: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). Im Chat mit dem Standardpräfix: ,allprice 125 0x0EED. Verwenden Sie als Schlüssel Basic Command.
- Der Modus gilt für nachfolgende Übertragungen, bis er deaktiviert wird. Eine Preisanfrage, die bereits vor der Aufnahme/Übertragung anhängig war, wird nicht automatisch erfüllt. Reagiert nicht auf Umbenennungsanfragen von Anbietern/Geschäften.
- Erfordert, dass der Container zu einem anderen Zeichen gehört, das dem Client/NPC bekannt ist. Die Berechtigung zur Verwaltung des Anbieters und die Angemessenheit des Preises werden vom Server überprüft. Der normale Rucksack, die Truhe auf dem Boden und das Land des Charakters erhalten keinen automatischen Preis.
- Bei einem Standardanbieter wird die Preisanfrage cliloc 1043303 unabhängig von der Sprache des Kunden erkannt. Systemtextaufforderungen, die mit Type in a price, Enter a price, Enter the price, Preis eingeben oder Preis eingeben beginnen, werden ebenfalls unterstützt. Es wird eine unbekannte Einladung zur manuellen Beantwortung hinterlassen.
- Die Serveranfragen ASCII und Unicode werden unterstützt. Wenn die Einladung nicht innerhalb von 10 Sekunden eintrifft, wird die verzögerte Antwort abgebrochen. Bei einem Massentransfer stoppt auch die Warteschlange. Bereits gesendete Antworten werden nicht zurückgerufen.
- Der Artikel eines anderen TYPE erhält keinen Preis. Wenn MassMove aktiviert ist, wartet die nächste Übermittlung auf die Verarbeitung der Preisanfrage; Eine unbekannte oder unangemessene Anfrage stoppt die Warteschlange, um eine Verwechslung von Elementen zu vermeiden.
- AllPrice() löscht ausstehende Preise und schaltet den Modus aus. TerminateAll(), Aufgeben, Sterben oder Kartenwechsel setzt auch den automatischen Preis zurück. Dieser Befehl ändert nicht die Preise bereits gelisteter Produkte.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage versendet. Der zweite Parameter filtert den TYPE des Artikels. Zu diesem Zeitpunkt werden `AllPrice` aufgerufen. Formen: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). Im Chat mit dem Standardpräfix: ,allprice 125 0x0EED. Verwenden Sie als Schlüssel Basic Command. Der Modus gilt für nachfolgende Übertragungen, bis er deaktiviert wird. Eine Preisanfrage, die bereits vor der Aufnahme/Übertragung anhängig war, wird nicht automatisch erfüllt. Reagiert nicht auf Umbenennungsanfragen von Anbietern/Geschäften. Erfordert, dass der Container zu einem anderen Charakter gehört, der dem Client/NPC bekannt ist. Die Berechtigung zur Verwaltung des Anbieters und die Angemessenheit des Preises werden vom Server überprüft. Der normale Rucksack, die Truhe auf dem Boden und das Land des Charakters erhalten keinen automatischen Preis. Bei einem Standardanbieter wird die Preisanfrage cliloc 1043303 unabhängig von der Sprache des Kunden erkannt. Systemtextaufforderungen, die mit Type in a price, Enter a price, Enter the price, Preis eingeben oder Preis eingeben beginnen, werden ebenfalls unterstützt. Es wird eine unbekannte Einladung zur manuellen Beantwortung hinterlassen. ASCII- und Unicode-Serveranfragen werden unterstützt. Wenn die Einladung nicht innerhalb von 10 Sekunden eintrifft, wird die verzögerte Antwort abgebrochen. Bei einem Massentransfer stoppt auch die Warteschlange. Bereits gesendete Antworten werden nicht zurückgerufen. Für einen anderen TYPE-Artikel wird kein Preis angegeben. Wenn MassMove aktiviert ist, wartet die nächste Übermittlung auf die Verarbeitung der Preisanfrage; Eine unbekannte oder unangemessene Anfrage stoppt die Warteschlange, um eine Verwechslung von Elementen zu vermeiden. AllPrice() löscht ausstehende Preise und schaltet den Modus aus. TerminateAll(), Aufgeben, Sterben oder Kartenwechsel setzt auch den automatischen Preis zurück. Dieser Befehl ändert nicht die Preise bereits gelisteter Produkte.

```csharp
case "allprice":
                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,
                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. AllPrice

Die `AllPrice`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void AllPrice(int price, int type)
            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AllPrice`.

Externes Befehlsergebnis: Unit: kein Wert. Activate AllPrice meldet Einschalten. Die Zeile sent price meldet die gesendete Antwort, nicht die Annahme des vom Server bestätigten Preises.


## Beispiele

### Ein Preis für Folgeartikel jeglicher Art

```vb
# Ein Preis für Folgeartikel jeglicher Art
#
# Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten
# aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein
# und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage
# versendet. Der zweite Parameter filtert den TYPE des Artikels.
#
# Unit: kein Wert. Activate AllPrice meldet Einschalten. Die Zeile sent price meldet die
# gesendete Antwort, nicht die Annahme des vom Server bestätigten Preises.

# price=125 – der Preis für jeden item in seiner Gesamtheit. type fehlt: Jeder Typ ist geeignet.
# Fügen Sie den Artikel nach dem Start manuell zum Inventar Ihres Lieferanten hinzu. Der Kunde
# antwortet auf eine Preisanfrage mit 125. Jeder weitere Artikel erhält bis zur Abschaltung den
# gleichen Preis.
# Print ähnelt nur der Aktion; Dieser Vorgang selbst überträgt nichts.

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- price=125 – der Preis für jeden item in seiner Gesamtheit. type fehlt: Jeder Typ ist geeignet.
- Fügen Sie den Artikel nach dem Start manuell zum Inventar Ihres Lieferanten hinzu. Der Kunde antwortet auf eine Preisanfrage mit 125. Jeder weitere Artikel erhält bis zur Abschaltung den gleichen Preis.
- Print ähnelt nur der Aktion; Dieser Vorgang selbst überträgt nichts.

### Automatischer Preis nur für einen bestimmten Typ

```vb
# Automatischer Preis nur für einen bestimmten Typ
#
# Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten
# aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein
# und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage
# versendet. Der zweite Parameter filtert den TYPE des Artikels.
#
# Unit: kein Wert. Activate AllPrice meldet Einschalten. Die Zeile sent price meldet die
# gesendete Antwort, nicht die Annahme des vom Server bestätigten Preises.

# salePrice wird als price=250 übertragen. itemType wird als type=0x0F7A übertragen, nicht als
# serial eines separaten Produkts.
# Der Preis 250 bezieht sich auf den gesamten ausgestellten Stapel. Der Befehl multipliziert den
# Preis nicht mit der Anzahl der darin enthaltenen Einheiten.
# Andere Typen bleiben ohne automatische Reaktion. Geben Sie für sie den Preis manuell ein oder
# schließen Sie AllPrice mit einem anderen Filter ein.

SUB PriceOnlyOneType()
    VAR itemType = '0x0F7A'
    VAR salePrice = 250
    UO.AllPrice(salePrice, itemType)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- salePrice wird als price=250 übertragen. itemType wird als type=0x0F7A übertragen, nicht als serial eines separaten Produkts.
- Der Preis 250 bezieht sich auf den gesamten ausgestellten Stapel. Der Befehl multipliziert den Preis nicht mit der Anzahl der darin enthaltenen Einheiten.
- Andere Typen bleiben ohne automatische Reaktion. Geben Sie für sie den Preis manuell ein oder schließen Sie AllPrice mit einem anderen Filter ein.

### Zeigen Sie Artikel ausdrücklich kostenlos an

```vb
# Zeigen Sie Artikel ausdrücklich kostenlos an
#
# Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten
# aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein
# und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage
# versendet. Der zweite Parameter filtert den TYPE des Artikels.
#
# Unit: kein Wert. Activate AllPrice meldet Einschalten. Die Zeile sent price meldet die
# gesendete Antwort, nicht die Annahme des vom Server bestätigten Preises.

# price=0 – Senden Sie die Zeichenfolge 0 als Preis an den Server. Dadurch wird der Dialog nicht
# abgebrochen oder beendet.
# type=0x0F7A beschränkt den kostenlosen Preis auf diesen Typ. Das Verhalten des kostenlosen
# Verkaufs hängt von den Serverregeln ab.

SUB FreeGoods()
    UO.AllPrice(0, '0x0F7A')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- price=0 – Senden Sie die Zeichenfolge 0 als Preis an den Server. Dadurch wird der Dialog nicht abgebrochen oder beendet.
- type=0x0F7A beschränkt den kostenlosen Preis auf diesen Typ. Das Verhalten des kostenlosen Verkaufs hängt von den Serverregeln ab.

### Deaktivieren Sie die automatische Preisgestaltung

```vb
# Deaktivieren Sie die automatische Preisgestaltung
#
# Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten
# aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein
# und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage
# versendet. Der zweite Parameter filtert den TYPE des Artikels.
#
# Unit: kein Wert. Activate AllPrice meldet Einschalten. Die Zeile sent price meldet die
# gesendete Antwort, nicht die Annahme des vom Server bestätigten Preises.

# Keine Argumente: Der Modus ist deaktiviert und ausstehende Antworten werden gelöscht.
# Der vom Server bereits festgelegte Preis ändert sich nicht. Die nächste Preisanfrage füllt der
# Nutzer selbst aus.

SUB StopPricing()
    UO.AllPrice()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Keine Argumente: Der Modus ist deaktiviert und ausstehende Antworten werden gelöscht.
- Der vom Server bereits festgelegte Preis ändert sich nicht. Die nächste Preisanfrage füllt der Nutzer selbst aus.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AllPrice) · [en](API-UO-AllPrice-en) · [uk](API-UO-AllPrice-uk) · [de](API-UO-AllPrice-de) · [fr](API-UO-AllPrice-fr) · [it](API-UO-AllPrice-it) · [es](API-UO-AllPrice-es) · [zh-tw](API-UO-AllPrice-zh-tw) · [ja](API-UO-AllPrice-ja) · [ko](API-UO-AllPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
