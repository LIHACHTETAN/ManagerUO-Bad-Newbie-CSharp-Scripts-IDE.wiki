[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Geschäfte und Händler

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Kauf, Verkauf, Store-Einträge, Verzögerungen und persönliche Händlerpreise. AllPrice und MassPriceMove verwenden das type des Elements, sofern in ihren Optionen angegeben.

## Kauf und Verkauf: Ablauf

[Vollständigen Katalog und Beispiele öffnen](DE-Shop-Lists)

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Buy | [UO.Buy](DE-UO-Topic-shops-vendors#uo-buy) |
| Sell | [UO.Sell](DE-UO-Topic-shops-vendors#uo-sell) |
| AutoBuy | [UO.AutoBuy](DE-UO-Topic-shops-vendors#uo-autobuy) |
| AutoSell | [UO.AutoSell](DE-UO-Topic-shops-vendors#uo-autosell) |
| Shop List | [UO.GetShopList](DE-UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [UO.Shop](DE-UO-Topic-shops-vendors#uo-shop) |
| Prices | [UO.GetPrice](DE-UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](DE-UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](DE-UO-Topic-shops-vendors#uo-masspricemove) |
| VendorMenu | [UO.VendorMenu](DE-UO-Topic-shops-vendors#uo-vendormenu) |
| SendShopReply | [UO.SendShopReply](DE-UO-Topic-shops-vendors#uo-sendshopreply) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Kaufen / Verkaufen

[UO.Buy](DE-UO-Topic-shops-vendors#uo-buy) · [UO.Sell](DE-UO-Topic-shops-vendors#uo-sell) · [UO.AutoBuy](DE-UO-Topic-shops-vendors#uo-autobuy) · [UO.AutoBuyEx](DE-UO-Topic-shops-vendors#uo-autobuyex) · [UO.AutoSell](DE-UO-Topic-shops-vendors#uo-autosell) · [UO.Shop](DE-UO-Topic-shops-vendors#uo-shop) · [UO.GetShopList](DE-UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [UO.VendorMenu](DE-UO-Topic-shops-vendors#uo-vendormenu) · [UO.SendShopReply](DE-UO-Topic-shops-vendors#uo-sendshopreply)

### Preise

[UO.GetPrice](DE-UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](DE-UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](DE-UO-Topic-shops-vendors#uo-masspricemove)

### Verzögerungen

[UO.GetAutoBuyDelay](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [UO.GetAutoSellDelay](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [UO.SetAutoBuyDelay](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [UO.SetAutoSellDelay](DE-UO-Topic-shops-vendors#uo-setautoselldelay)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.AllPrice

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-shops-vendors#uo-allprice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-shops-vendors#uo-masspricemove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## Vollständige Befehlsreferenz

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uo-allprice) · [Русский](RU-UO-Topic-shops-vendors#uo-allprice) · [English](EN-UO-Topic-shops-vendors#uo-allprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-allprice) · [Français](FR-UO-Topic-shops-vendors#uo-allprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-allprice) · [Español](ES-UO-Topic-shops-vendors#uo-allprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-allprice) · [日本語](JA-UO-Topic-shops-vendors#uo-allprice) · [한국어](KO-UO-Topic-shops-vendors#uo-allprice)

<a name="uo-allprice-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage versendet. Der zweite Parameter filtert den TYPE des Elements.

<a name="uo-allprice-parameter"></a>
### Parameter

- `price` – Der erste Parameter ist der Gesamtpreis für den gesamten ausgestellten Artikel/Stapel, von 0 bis 2147483647. 125 bedeutet Preis 125. 0 – eindeutig Nullpreis (kostenlos, wenn der Server dies zulässt), kein Herunterfahren. Ein negativer Wert schaltet den Modus aus; UO.AllPrice() ohne Argumente wird empfohlen.
- `type` – Der zweite optionale Parameter ist TYPE/Grafik von 0 bis 65535, eine Zahl oder eine Hexadezimalzeichenfolge, zum Beispiel 0x0EED. 0 oder Abwesenheit – alle Arten. Artikelserie und Objektname sind nicht geeignet. Farbe wird nicht gefiltert.

<a name="uo-allprice-rückgabewert"></a>
### Rückgabewert

void: kein Wert. Aktivieren AllPrice meldet Aktivierung. Die gesendete Preiszeile zeigt an, dass die Antwort gesendet wurde, nicht die Annahme des vom Server bestätigten Preises.

<a name="uo-allprice-verhalten"></a>
### Verhalten

- Der Modus gilt für nachfolgende Übertragungen, bis er ausgeschaltet wird. Eine Preisanfrage, die bereits vor der Aufnahme/Übertragung anhängig war, wird nicht automatisch erfüllt. Reagiert nicht auf Umbenennungsanfragen von Anbietern/Geschäften.
- Erfordert, dass der Container zu einem anderen Charakter/NPC gehört, der dem Client bekannt ist. Die Berechtigung zur Verwaltung des Anbieters und die Angemessenheit des Preises werden vom Server überprüft. Der normale Rucksack, die Truhe auf dem Boden und das Land des Charakters erhalten keinen automatischen Preis.
- Bei einem Standardanbieter wird die Preisanfrage von cliloc 1043303 unabhängig von der Sprache des Kunden erkannt. Systemtextaufforderungen, die mit „Preis eingeben“, „Preis eingeben“, „Preis eingeben“, „Preis eingeben“ oder „Preis eingeben“ beginnen, werden ebenfalls unterstützt. Es wird eine unbekannte Einladung zur manuellen Beantwortung hinterlassen.
- ASCII- und Unicode-Serverabfragen werden unterstützt. Wenn die Einladung nicht innerhalb von 10 Sekunden eintrifft, wird die verzögerte Antwort abgebrochen. Bei einem Massentransfer stoppt auch die Warteschlange. Bereits gesendete Antworten werden nicht zurückgerufen.
- Der andere TYPE-Artikel erhält keinen Preis. Wenn MassMove aktiviert ist, wartet die nächste Einreichung auf die Bearbeitung der Preisanfrage; Eine unbekannte oder unangemessene Anfrage stoppt die Warteschlange, um eine Verwechslung von Elementen zu vermeiden.
- AllPrice() löscht ausstehende Preise und schaltet den Modus aus. TerminateAll(), Aufgeben, Sterben oder Kartenwechsel setzt auch den automatischen Preis zurück. Dieser Befehl ändert nicht die Preise bereits gelisteter Produkte.

<a name="uo-allprice-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-allprice-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1-ein-preis-für-folgeartikel-jeglicher-art--direktskript"></a>
#### 1. Ein Preis für Folgeartikel jeglicher Art – Direktskript

**Parameter und Ablauf:**

- preis=125 – der Gesamtpreis jedes Artikels. type fehlt: alle Typen sind geeignet.
- Fügen Sie den Artikel nach dem Start manuell zum Inventar Ihres Lieferanten hinzu. Auf eine Preisanfrage antwortet der Kunde mit 125. Jeder weitere Artikel erhält bis zur Abschaltung den gleichen Preis.
- Print ähnelt nur der Aktion; Dieser Vorgang selbst überträgt nichts.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2-automatischer-preis-nur-für-einen-bestimmten-typ--skriptfunktion"></a>
#### 2. Automatischer Preis nur für einen bestimmten Typ – Skriptfunktion

**Parameter und Ablauf:**

- salePrice wird als Preis=250 übertragen. itemType wird als type=0x0F7A übertragen, nicht als serial eines separaten Produkts.
- Der Preis 250 bezieht sich auf den gesamten angezeigten Stapel. Der Befehl multipliziert den Preis nicht mit der Anzahl der darin enthaltenen Einheiten.
- Andere Typen bleiben ohne automatische Reaktion. Geben Sie für diese den Preis manuell ein oder fügen Sie AllPrice mit einem anderen Filter hinzu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3-explizit-elemente-kostenlos-verfügbar-machen--skriptklasse"></a>
#### 3. Explizit Elemente kostenlos verfügbar machen – Skriptklasse

**Parameter und Ablauf:**

- preis=0 – Senden Sie die Zeichenfolge 0 als Preis an den Server. Dadurch wird der Dialog nicht abgebrochen oder beendet.
- type=0x0F7A begrenzt den kostenlosen Preis auf diesen Typ. Das Verhalten des kostenlosen Verkaufs hängt von den Serverregeln ab.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4-automatische-preisgestaltung-deaktivieren--direktskript"></a>
#### 4. Automatische Preisgestaltung deaktivieren – Direktskript

**Parameter und Ablauf:**

- Keine Argumente: Der Modus ist deaktiviert und ausstehende Antworten werden gelöscht.
- Der vom Server bereits festgelegte Preis ändert sich nicht. Die nächste Preisanfrage füllt der Nutzer selbst aus.

<a name="uo-allprice-shop-listen--kauf--und-verkaufslisten"></a>
### Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](DE-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Parameter:** `price` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](DE-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Parameter:** `price` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](DE-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

### C#-Signaturen

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.

### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuy 0x0E21 -1 10
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

### C#-Signaturen

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.
- `maxPrice` / `price` — Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt.
- `name` — Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen.

### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

### C#-Signaturen

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.

### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoSell 0x0F51 -1 3
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

### C#-Signaturen

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.
- `maxPrice` / `price` — Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt.
- `name` — Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen.

Standardwert: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

### C#-Signaturen

```csharp
void UO.ClearShopList();
```

### Zweck

Leert Kauf-/Verkaufsregeln dieses Besitzers und deaktiviert beide Automatiken. Listendefinitionen und Beuteregeln bleiben erhalten. Bereits gesendete Serveranfragen werden nicht zurückgenommen.

### Parameter

Keine Parameter.

### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.AutoBuyEnabled());
UO.Print("Sell enabled: " + UO.AutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,ClearShopList
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-getautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-getautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

### C#-Signaturen

```csharp
dynamic UO.GetAutoBuyDelay();
```

### Zweck

Verzögerung automatischer Käufe.

### Parameter

Keine Parameter.

### Rückgabewert

`dynamic` → CLR `int`.

Standardwert: `3`.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,GetAutoBuyDelay
```

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-getautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-getautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

### C#-Signaturen

```csharp
dynamic UO.GetAutoSellDelay();
```

### Zweck

Verzögerung automatischer Verkäufe.

### Parameter

Keine Parameter.

### Rückgabewert

`dynamic` → CLR `int`.

Standardwert: `3`.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,GetAutoSellDelay
```

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uo-getprice) · [Русский](RU-UO-Topic-shops-vendors#uo-getprice) · [English](EN-UO-Topic-shops-vendors#uo-getprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getprice) · [Français](FR-UO-Topic-shops-vendors#uo-getprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-getprice) · [Español](ES-UO-Topic-shops-vendors#uo-getprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getprice) · [日本語](JA-UO-Topic-shops-vendors#uo-getprice) · [한국어](KO-UO-Topic-shops-vendors#uo-getprice)

<a name="uo-getprice-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPrice(object? objID);
```

Liest den Item.Price, der dem Kunden für den serial-Artikel bekannt ist.

<a name="uo-getprice-parameter"></a>
### Parameter

- `objID` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="uo-getprice-rückgabewert"></a>
### Rückgabewert

int – ungeprüfte Konvertierung von uint Item.Price in int. Ein fehlendes Element ergibt 0; Preise über 2147483647 werden als negative int angezeigt.

<a name="uo-getprice-verhalten"></a>
### Verhalten

- Das Team fordert keinen Anbietervorschlag an. Der Wert hängt von den zuvor vom Client empfangenen Daten ab. Null kann auf einen unbekannten/Null-Preis oder das Fehlen eines Artikels hinweisen; Um ein Objekt zu überprüfen, verwenden Sie Exists.

<a name="uo-getprice-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getprice-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1-preis-des-ausgewählten-artikels--direktes-skript"></a>
#### 1. Preis des ausgewählten Artikels – direktes Skript

**Parameter und Ablauf:**

- Das Ergebnis ist ein zwischengespeicherter Item.Price.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2-null-serial--skriptfunktion"></a>
#### 2. Null serial – Skriptfunktion

**Parameter und Ablauf:**

- Ein fehlendes Element ergibt 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3-preisschnappschuss--skriptklasse"></a>
#### 3. Preisschnappschuss – Skriptklasse

**Parameter und Ablauf:**

- Nur ein neuer Aufruf liest das Modell erneut; Die Pause selbst verlangt keinen Preis.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e2ce8e4784b7520d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](DE-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uo-getshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-getshoplist) · [English](EN-UO-Topic-shops-vendors#uo-getshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-getshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-getshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-getshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-getshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-getshoplist)

<a name="uo-getshoplist-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetShopList();
```

Liest die Produkte des letzten aktiven Angebots des NPC-Verkäufers. Ermöglicht die Überprüfung von Art, Menge und Preis vor dem Kauf oder Verkauf.

<a name="uo-getshoplist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getshoplist-rückgabewert"></a>
### Rückgabewert

Array von string – Array von Strings, Indizes von 0. Jede Zeile: serial|graphic|hue|Betrag|Preis|Name. Seriell – ID spezifische Position, graphic – Typ, hue – Farbe; Die ersten drei Felder werden im 0x-Format geschrieben. Menge – verfügbare Einheiten abzüglich des Entwurfs im Fenster, Preis – Preis einer Einheit, Name – Name. Dies ist keine serial-Liste und keine bool-Liste. Wenn kein Angebot vorliegt, ist das Array leer. Der Name kann | enthalten: Die ersten fünf Trennzeichen definieren die Felder, der Rest ist der Name.

<a name="uo-getshoplist-verhalten"></a>
### Verhalten

- Öffnen Sie zunächst als normale Spielaktion einen Kauf oder Verkauf am gewünschten NPC und warten Sie, bis der Server ein Angebot macht. Diese Teams selbst suchen nicht nach einem Verkäufer, eröffnen keinen Handel, legen keinen Preis für einen persönlichen Verkäufer fest und übertragen keine Gegenstände zwischen Truhen. ID des Verkäufers wird nicht als Parameter übergeben: Bei mehreren Angeboten wird das letzte verwendet.
- Im Manager wird das Angebot in der Spielsitzung gespeichert. Beim Schließen des grafischen Clients werden der Vorschlag und der Entwurf gespeichert, beim Öffnen wird das Fenster wiederhergestellt. Durch Schließen des Stores selbst, Antworten, Schließen des Servers oder Trennen der Verbindung wird das Angebot entfernt. Autobuy/Autosell BadNewbie kann es vor dem Skript verarbeiten.
- Beim Lesen werden keine Anfragen an den Server gesendet. Dies ist eine Momentaufnahme der bereits erhaltenen Lieferung, keine Garantie für den aktuellen Bestand an NPC. Das Mengenfeld spiegelt die Einheiten wider, nicht die Anzahl der Reihen/Stapel. ArrayLength(Zeilen) zählt Positionen. Preise hier lesen Sie GetShopList; SendShopReply akzeptiert den Preis nicht.
- Die explizite Liste ersetzt den Entwurf und wird ihm nicht hinzugefügt. Durch Wiederholen eines serial wird die Menge addiert; Die Gesamtsumme ist durch die Gesamtmenge des Artikels im Angebot begrenzt. Unbekannt serial, falsche oder nicht positive Menge lehnt die gesamte Antwort vor dem Absenden ab und speichert das Angebot. Wenn kein Satz vorhanden ist, meldet SendShopReply einen Fehler. Die Zeile „0“ ist kein Rückgängig-Befehl; verwenden "".

<a name="uo-getshoplist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getshoplist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1-erste-position-analysieren--direktes-skript"></a>
#### 1. Erste Position analysieren – direktes Skript

**Parameter und Ablauf:**

- GetWord verwendet den Index von 0: 0 - serial, 1 - graphic, 2 - hue, 3 - Menge, 4 - Preis. Vor rows[0] wird die Länge des Arrays überprüft.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-getshoplist-2-kaufen-sie-bis-zu-zehn-bandagen-zum-limitierten-preis--script-funktion"></a>
#### 2. Kaufen Sie bis zu zehn Bandagen zum limitierten Preis – Script-Funktion

**Parameter und Ablauf:**

- Nur für das KAUF-Angebot vor der Eröffnung. 0x0E21 – Bandagen, 5 – maximaler Stückpreis, 10 – erforderliche Menge. Die erste geeignete Position wird eingenommen; genaues serial wird aus dem Satz gelesen. Der Code löst nicht den eigentlichen Kauf aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-getshoplist-3-berechnen-sie-den-verfügbaren-bestand-des-ausgewählten-typs--szenarioklasse"></a>
#### 3. Berechnen Sie den verfügbaren Bestand des ausgewählten Typs – Szenarioklasse

**Parameter und Ablauf:**

- Die Hilfsfunktion ist vollständig angegeben: Sie summiert das Betragsfeld aller Positionen des angegebenen Typs. Wenn die Klausel leer ist, wird 0 zurückgegeben; Dies ist die Anzahl der verfügbaren Einheiten, nicht die Anzahl der Tiere oder Gegenstände des Charakters.

<a name="uo-getshoplist-shop-listen--kauf--und-verkaufslisten"></a>
### Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](DE-Runtime-Helpers-3#helper-379443e621178acc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](DE-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uo-masspricemove) · [Русский](RU-UO-Topic-shops-vendors#uo-masspricemove) · [English](EN-UO-Topic-shops-vendors#uo-masspricemove) · [Deutsch](DE-UO-Topic-shops-vendors#uo-masspricemove) · [Français](FR-UO-Topic-shops-vendors#uo-masspricemove) · [Italiano](IT-UO-Topic-shops-vendors#uo-masspricemove) · [Español](ES-UO-Topic-shops-vendors#uo-masspricemove) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-masspricemove) · [日本語](JA-UO-Topic-shops-vendors#uo-masspricemove) · [한국어](KO-UO-Topic-shops-vendors#uo-masspricemove)

<a name="uo-masspricemove-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisauszeichnung im Bestand Ihres Lieferanten. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen und gilt als ein Artikel; Nach seiner Preisanfrage antwortet der Kunde und setzt die Warteschlange erst dann fort.

<a name="uo-masspricemove-parameter"></a>
### Parameter

- `delay` – Der erste Parameter ist die Verzögerung zwischen Übertragungsanforderungen in Millisekunden, eine Ganzzahl von 0 bis 2147483647. 350 bedeutet 0,35 Sekunden. Mit 0 wird pro Spielframe nicht mehr als ein nächster Carry gesendet. Zu GrabDelay wird keine Verzögerung hinzugefügt. Ein negativer Wert deaktiviert den Modus und löscht die Warteschlange. zum Ausschalten ist eine eindeutige UO.MassPriceMove()-Notation zu bevorzugen.
- `quantity` – Der zweite Parameter ist das TOTAL-Limit einzelner Artikel (Artikel), einschließlich der ersten manuellen Übertragung. Ein Stapel gilt als ein Artikel, unabhängig von der Menge darin. 50 bedeutet bis zu 50 ganze Stapel oder 50 einzelne Artikel. Der Stapel wird bei diesem Limit NICHT geteilt. 0 – alle passenden Artikel. Negative Werte sind nicht zulässig.
- `type` – Der dritte Parameter ist der Artikeltypcode (Grafik/Typ), die Ganzzahl 0..65535, zum Beispiel 0x0EED oder die Zeichenfolge „0x0EED“ für Gold. Dies ist NICHT serial/ID und NICHT der Name AddObject. 0 bestimmt den Typ durch die erste manuelle Übertragung. Bei einem expliziten Typ wird die Warteschlange durch Ziehen eines anderen Typs nicht aktiviert; Der Modus wartet weiterhin auf ein passendes Element.
- `price` – Der vierte erforderliche Parameter ist der Gesamtpreis 0..2147483647 für jeden angezeigten vollständigen Artikel/Stapel. 0 bedeutet frei, kein Herunterfahren. Negativer Preis wird abgelehnt.
- `destination` – Der fünfte optionale Parameter ist serial oder der gespeicherte Name des Containers im Inventar Ihres Anbieters. Bei Fehlen wird es aus dem manuellen Reset übernommen. Von einem gewöhnlichen Rucksack, einer Truhe am Boden und dem Ziel=0 wird hier abgewichen: Es ist unmöglich, einen Preis am Boden festzulegen.
- `x` – Sechster Parameter – X im Vendor-Container: -1 oder 65535 für automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit Y und Z angezeigt.
- `y` – Siebter Parameter – Y im Vendor-Container: -1/65535 für automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit X und Z angegeben.
- `z` – Der achte Parameter ist die Höhe -128..127, innerhalb des Containers normalerweise 0. Ohne explizites X/Y/Z werden mit einem gegebenen Ziel -1,-1,0 verwendet; Beim manuellen Zuweisen wird der Reset-Speicherort übernommen.

<a name="uo-masspricemove-rückgabewert"></a>
### Rückgabewert

void: kein Wert. Durch Aktivieren von MassPriceMove wird die manuelle Probenwartezeit aktiviert. Übertragungs- und Preisnachrichten weisen auf eingereichte Anfragen hin und stellen keine Garantie für die Serverakzeptanz dar.

<a name="uo-masspricemove-verhalten"></a>
### Verhalten

- Formulare mit den Argumenten 0, 4, 5 oder 8. Genaue Reihenfolge: Verzögerung, Menge, type, Preis, Ziel, x, y, z. Partielle Koordinatentripel werden nicht unterstützt.
- Rufen Sie zuerst den Befehl auf, heben Sie dann das gesamte entsprechende Element auf und ziehen Sie es. Geben Sie 0 ein und merken Sie sich TYPE; Ein expliziter Typ überspringt manuelle Umbrüche anderer Typen. Als Quelle wird immer das erste passende Element übernommen.
- Die Menge beinhaltet den ersten manuellen Artikel. 50 bedeutet 50 volle Stapel von 100, nicht 50 Einheiten vom Stapel. 0 – alle geeigneten geraden Gegenstände. Die Farbe wird nicht gefiltert und verschachtelte Container werden nicht erweitert.
- Es gelten die AllPrice-Preisanfrageerkennungsregeln, einschließlich ASCII/Unicode und 10-Sekunden-Wartezeit. Pausenverzögerung – Mindestintervall: Ein langsamer Server erhöht es, um die Preise nicht zu verwirren.
- Der allgemeine Modus AllPrice muss nicht aktiviert werden. Der Preis dieser Operation hat Vorrang vor AllPrice. Das Ändern des Preises AllPrice oder das manuelle Übertragen zusätzlicher Artikel während der Warteschlange wird nicht empfohlen: Eine unbekannte Antwort oder ein Serverausfall unterbricht die Warteschlange.
- MassPriceMove() schaltet die aktuelle Übertragungswarteschlange ab und bricht die ausstehende Preisantwort ab; das allgemeine AllPrice, sofern es separat aktiviert wurde, bleibt erhalten. TerminateAll() schaltet beide Modi aus. Dies ist eine Warteschlange, die mit MassMove gemeinsam ist: Die neue Aktivierung ersetzt die alte.
- Wird die Preisanfrage nicht erkannt, verlässt der Befehl den Dialog zur manuellen Eingabe und stoppt weitere Übertragungen. Serverausfall, Tod, Kartenänderung und nicht verfügbare Gegenstände/Container funktionieren ebenfalls nicht mehr.
- Wiederholtes korrektes Aufrufen desselben Befehls, während der Modus noch auf das erste Ziehen mit der Maus wartet, schaltet das Warten ab: Deaktivieren MassMove/MassPriceMove erscheint direkt im Spielfenster. Beim nächsten Anruf wird der Modus wieder aktiviert. Verwenden Sie nach der ersten Übertragung das Formular ohne Argumente, um die verbleibende Warteschlange zu stoppen. Bereits gesendete Anfragen werden nicht zurückgesetzt.

<a name="uo-masspricemove-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-masspricemove-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-50-stapel-mit-preis-verschieben-typ-mit-der-maus-bestimmen--direktskript"></a>
#### 1. 50 Stapel mit Preis verschieben, Typ mit der Maus bestimmen – Direktskript

**Parameter und Ablauf:**

- Verzögerung=350 ms; Menge=50 der einzelnen Artikel, einschließlich des ersten manuellen Artikels; type=0 merkt sich das TYPE-Beispiel; Preis=125 für jeden gesamten Artikel.
- Ziel und Koordinaten fehlen: Ziehen Sie die Probe direkt in das Inventar Ihres Anbieters.
- Wenn die ursprünglichen Stapel 100 sind, werden maximal 50 volle Stapel übertragen. Jeder erhält nach der Serveranfrage einen Preis 125.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2-alle-artikel-eines-bekannten-typs-in-den-ausgewählten-lieferantenbeutel--skriptfunktion"></a>
#### 2. Alle Artikel eines bekannten Typs in den ausgewählten Lieferantenbeutel – Skriptfunktion

**Parameter und Ablauf:**

- AddObject fordert Sie auf, eine Lieferantentasche auszuwählen und speichert sie als Vendor_bag. Dies ist das ID-Ziel; type bleibt Code 0x0F7A.
- Verzögerung=500, Menge=0 ohne Begrenzung, type=0x0F7A, Preis=250, Ziel=vendor_bag.
- X/Y/Z fehlt: -1,-1,0. Um eine Warteschlange zu starten, ziehen Sie manuell ein Element des entsprechenden Typs; Daraus wird der Originalbeutel ermittelt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-geben-sie-alle-acht-parameter-und-die-position-innerhalb-der-tasche-an--szenarioklasse"></a>
#### 3. Geben Sie alle acht Parameter und die Position innerhalb der Tasche an – Szenarioklasse

**Parameter und Ablauf:**

- Verzögerung=350 ms; Menge=10 volle Artikel; type=itemType=0x0EED; Preis=1000 für jeden vollen Stapel.
- Destination=vendorBag ist das echte ID der Taschen Ihres Lieferanten. Ersetzen Sie das Beispiel. Dies ist der fünfte Parameter, nicht der vierte.
- x=60, y=70 ist der Platz in dieser Tasche, z=0. Dies sind nicht die Koordinaten des Charakters auf der Karte.
- Nach dem Aufruf ziehen Sie das entsprechende Sample manuell per Drag & Drop aus der Quelle. Wenn der Server die Platzierung ablehnt, werden weitere Anfragen gestoppt.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4-warteschlange-abbrechen-und-ausstehende-preisantwort--direktes-skript"></a>
#### 4. Warteschlange abbrechen und ausstehende Preisantwort – direktes Skript

**Parameter und Ablauf:**

- Ohne Argumente deaktiviert der Befehl die allgemeine Massenübertragungswarteschlange und löscht die ausstehende Preisantwort.
- Bereits vom Server akzeptierte Preise und Überweisungen werden nicht zurückgesetzt. Um andere Vorgänge zu stoppen und AllPrice separat zu aktivieren, verwenden Sie UO.TerminateAll().

<a name="uo-masspricemove-shop-listen--kauf--und-verkaufslisten"></a>
### Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uo-sell) · [English](EN-UO-Topic-shops-vendors#uo-sell) · [Русский](RU-UO-Topic-shops-vendors#uo-sell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sell) · [Français](FR-UO-Topic-shops-vendors#uo-sell) · [Italiano](IT-UO-Topic-shops-vendors#uo-sell) · [Español](ES-UO-Topic-shops-vendors#uo-sell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sell) · [日本語](JA-UO-Topic-shops-vendors#uo-sell) · [한국어](KO-UO-Topic-shops-vendors#uo-sell)

### C#-Signaturen

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.

Standardwert: `color=-1`, `quantity=1`.

### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,Sell 0x0F51 -1 3
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uo-sendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uo-sendshopreply) · [English](EN-UO-Topic-shops-vendors#uo-sendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sendshopreply) · [Français](FR-UO-Topic-shops-vendors#uo-sendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uo-sendshopreply) · [Español](ES-UO-Topic-shops-vendors#uo-sendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uo-sendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uo-sendshopreply)

<a name="uo-sendshopreply-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SendShopReply(object? reply);
```

Sendet die Produktauswahl an das letzte aktive Angebot des NPC-Verkäufers. Die Richtung der Transaktion wird durch das Angebot bestimmt: Kauf von NPC oder Verkauf an ihn.

<a name="uo-sendshopreply-parameter"></a>
### Parameter

- `reply` – String: „serial:quantity“; mehrere Positionen werden durch |, ; getrennt oder Komma. Anstelle von: sagen wir =. Seriell – ID Positionen von GetShopList, dezimal oder 0x, nicht graphic und nicht ID Verkäufer. Die Menge ist eine positive ganze Zahl von Einsen, nicht die Anzahl der Stapel. ohne es wird 1 genommen. „Akzeptieren“ berücksichtigt keine Groß-/Kleinschreibung oder „1“ bestätigt das Entwurfsfenster; Eine leere Zeile bricht die Transaktion mit einer leeren Antwort ab.

<a name="uo-sendshopreply-rückgabewert"></a>
### Rückgabewert

void - Es gibt keinen Rückgabewert: weder true/false, noch den Betrag, noch die Kaufbestätigung. Der Server entscheidet, ob die Transaktion gültig ist. Überprüfen Sie nach dem Absenden, ob aktualisierte Artikel, Gold oder Servernachrichten vorhanden sind.

<a name="uo-sendshopreply-verhalten"></a>
### Verhalten

- Öffnen Sie zunächst als normale Spielaktion einen Kauf oder Verkauf am gewünschten NPC und warten Sie, bis der Server ein Angebot macht. Diese Teams selbst suchen nicht nach einem Verkäufer, eröffnen keinen Handel, legen keinen Preis für einen persönlichen Verkäufer fest und übertragen keine Gegenstände zwischen Truhen. ID des Verkäufers wird nicht als Parameter übergeben: Bei mehreren Angeboten wird das letzte verwendet.
- Im Manager wird das Angebot in der Spielsitzung gespeichert. Beim Schließen des grafischen Clients werden der Vorschlag und der Entwurf gespeichert, beim Öffnen wird das Fenster wiederhergestellt. Durch Schließen des Stores selbst, Antworten, Schließen des Servers oder Trennen der Verbindung wird das Angebot entfernt. Autobuy/Autosell BadNewbie kann es vor dem Skript verarbeiten.
- Beim Lesen werden keine Anfragen an den Server gesendet. Dies ist eine Momentaufnahme der bereits erhaltenen Lieferung, keine Garantie für den aktuellen Bestand an NPC. Das Mengenfeld spiegelt die Einheiten wider, nicht die Anzahl der Reihen/Stapel. ArrayLength(Zeilen) zählt Positionen. Preise hier lesen Sie GetShopList; SendShopReply akzeptiert den Preis nicht.
- Die explizite Liste ersetzt den Entwurf und wird ihm nicht hinzugefügt. Durch Wiederholen eines serial wird die Menge addiert; Die Gesamtsumme ist durch die Gesamtmenge des Artikels im Angebot begrenzt. Unbekannt serial, falsche oder nicht positive Menge lehnt die gesamte Antwort vor dem Absenden ab und speichert das Angebot. Wenn kein Satz vorhanden ist, meldet SendShopReply einen Fehler. Die Zeile „0“ ist kein Rückgängig-Befehl; verwenden "".

<a name="uo-sendshopreply-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-sendshopreply-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1-wählen-sie-bis-zu-drei-einheiten-der-ersten-position-aus--direktskript"></a>
#### 1. Wählen Sie bis zu drei Einheiten der ersten Position aus – Direktskript

**Parameter und Ablauf:**

- Bis zu 3 erste Positionseinheiten werden ausgewählt; serial ist nicht harthäutig. Bei einem Kaufangebot handelt es sich um einen Kauf, bei einem Verkaufsangebot um einen Verkauf. Prüfen Sie, welches Angebot Sie geöffnet haben.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-sendshopreply-2-wählen-sie-jeweils-einen-artikel-innerhalb-der-budget-skriptfunktion-aus"></a>
#### 2. Wählen Sie jeweils einen Artikel innerhalb der Budget-Skriptfunktion aus

**Parameter und Ablauf:**

- Nur für KAUF-Angebot: Budget 30, Typ 0x0E21. Von jedem förderfähigen Artikel wird eine Einheit ausgewählt, wenn der Preis positiv ist und innerhalb des verbleibenden Budgets liegt. Die Zeichenfolge wird mit |; verkettet. ein SendShopReply sendet die gesamte Auswahl.

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-sendshopreply-3-fensterentwurf-bestätigen--skriptklasse"></a>
#### 3. Fensterentwurf bestätigen – Skriptklasse

**Parameter und Ablauf:**

- Mengen im Schaufenster vorwählen. „Akzeptieren“ sendet genau diesen Entwurf; Nach dem Schließen des Spielfensters wird es gespeichert. Wenn nichts ausgewählt ist, wird eine leere Antwort gesendet. „1“ ist ein Synonym für Bestätigung, nicht für serial Betreff.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4-angebot-stornieren--direktskript"></a>
#### 4. Angebot stornieren – Direktskript

**Parameter und Ablauf:**

- Eine leere Zeile sendet eine leere Antwort und schließt das aktive Angebot. Die GetShopList-Prüfung vermeidet den Aufruf, wenn keine Güter vorhanden sind, unterscheidet aber nicht zwischen einem leeren und einem fehlenden Satz.

<a name="uo-sendshopreply-shop-listen--kauf--und-verkaufslisten"></a>
### Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**Parameter:** `reply` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](DE-Runtime-Helpers-A#helper-ac096816286b3ce8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](DE-Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

### C#-Signaturen

```csharp
void UO.SetAutoBuyDelay(object? value);
```

### Zweck

Verzögerung automatischer Käufe.

### Parameter

`value` — Verzögerung automatischer Käufe. Millisekunden. `0…65535`.

### Rückgabewert

`void`.

Standardwert: `3`.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,SetAutoBuyDelay 0
```

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

### C#-Signaturen

```csharp
void UO.SetAutoSellDelay(object? value);
```

### Zweck

Verzögerung automatischer Verkäufe.

### Parameter

`value` — Verzögerung automatischer Verkäufe. Millisekunden. `0…65535`.

### Rückgabewert

`void`.

Standardwert: `3`.

### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

### Tatsächliches Verhalten

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,SetAutoSellDelay 0
```

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uo-shop) · [Русский](RU-UO-Topic-shops-vendors#uo-shop) · [English](EN-UO-Topic-shops-vendors#uo-shop) · [Deutsch](DE-UO-Topic-shops-vendors#uo-shop) · [Français](FR-UO-Topic-shops-vendors#uo-shop) · [Italiano](IT-UO-Topic-shops-vendors#uo-shop) · [Español](ES-UO-Topic-shops-vendors#uo-shop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-shop) · [日本語](JA-UO-Topic-shops-vendors#uo-shop) · [한국어](KO-UO-Topic-shops-vendors#uo-shop)

<a name="uo-shop-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Shop();
```

Druckt eine lokale Liste der Handelslinien.

<a name="uo-shop-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-shop-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-shop-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias liest Bridge.GetShopList und verkettet die Zeilen über „|“ für SystemMessage. Das Verkäufermenü öffnet sich nicht, der Kauf/Verkauf wird nicht durchgeführt.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-shop-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-shop-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Druckt eine lokale Liste der Handelslinien.

```csharp
UO.Shop();
```

<a name="uo-shop-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias liest Bridge.GetShopList und verkettet die Zeilen über „|“ für SystemMessage. Das Verkäufermenü öffnet sich nicht, der Kauf/Verkauf wird nicht durchgeführt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-4#helper-4d33b58c3cd2975f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](DE-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uo-vendormenu) · [Русский](RU-UO-Topic-shops-vendors#uo-vendormenu) · [English](EN-UO-Topic-shops-vendors#uo-vendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uo-vendormenu) · [Français](FR-UO-Topic-shops-vendors#uo-vendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uo-vendormenu) · [Español](ES-UO-Topic-shops-vendors#uo-vendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-vendormenu) · [日本語](JA-UO-Topic-shops-vendors#uo-vendormenu) · [한국어](KO-UO-Topic-shops-vendors#uo-vendormenu)

<a name="uo-vendormenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Verwendet einen Verkäufer oder registriert einen permanenten Menü-Hook.

<a name="uo-vendormenu-parameter"></a>
### Parameter

- `vendor` – Formular mit einem Argument: serial/Alias ​​des Verkäuferobjekts.
- `menu` – Ein Formular mit zwei Argumenten: einem Titel und einem Menüelement, beide als Text. Dies ist eine andere Operation; das erste Argument ist nicht serial.
- `choice` – Ein Formular mit zwei Argumenten: einem Titel und einem Menüelement, beide als Text. Dies ist eine andere Operation; das erste Argument ist nicht serial.

<a name="uo-vendormenu-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-vendormenu-verhalten"></a>
### Verhalten

- Ein Argument nennt Bridge.UseObject. Die beiden Argumente rufen „bridge.AddMenuHook(menu,choice,true)“ auf, wobei „true“ einen wiederholbaren Hook bedeutet.
- Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Der registrierte Hook wirkt auf die nächsten passenden Menüs, bis er abgebrochen wird.
- Bei Menü-/Auswahlformularen wählt der Manager das erste Menü aus, dessen Titel Eingabeaufforderung enthält, ohne Berücksichtigung der Groß- und Kleinschreibung; SessionMenu wählt das erste Element aus, dessen Name eine Auswahl enthält, wobei die Groß- und Kleinschreibung ebenfalls nicht berücksichtigt wird. Leerer Text ist für jeden geeignet; Numerischer Text ist ein Fragment des Namens, kein Index. Bei erfolgreicher Auswahl wird eine Antwort gesendet und das lokale Menü geschlossen. Ein einmaliger Hook wird erst nach erfolgreicher Auswahl gelöscht; Es bleibt ein permanenter Haken übrig.

<a name="uo-vendormenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-vendormenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet einen Verkäufer oder registriert einen permanenten Menü-Hook.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ein Argument nennt Bridge.UseObject. Die beiden Argumente rufen „bridge.AddMenuHook(menu,choice,true)“ auf, wobei „true“ einen wiederholbaren Hook bedeutet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Der registrierte Hook wirkt auf die nächsten passenden Menüs, bis er abgebrochen wird.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**Parameter:** `vendor` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](DE-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**Parameter:** `menu` (Any), `choice` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](DE-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
