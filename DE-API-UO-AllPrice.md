[Українська](API-UO-AllPrice) · [Русский](RU-API-UO-AllPrice) · [English](EN-API-UO-AllPrice) · [Deutsch](DE-API-UO-AllPrice) · [Français](FR-API-UO-AllPrice) · [Italiano](IT-API-UO-AllPrice) · [Español](ES-API-UO-AllPrice) · [繁體中文](ZH-TW-API-UO-AllPrice) · [日本語](JA-API-UO-AllPrice) · [한국어](KO-API-UO-AllPrice)

# UO.AllPrice

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AllPrice();
void UO.AllPrice(object? arg0);
void UO.AllPrice(object? arg0, object? arg1);
```

Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage versendet. Der zweite Parameter filtert den TYPE des Elements.

## Parameter

- `price` – Der erste Parameter ist der Gesamtpreis für den gesamten ausgestellten Artikel/Stapel, von 0 bis 2147483647. 125 bedeutet Preis 125. 0 – eindeutig Nullpreis (kostenlos, wenn der Server dies zulässt), kein Herunterfahren. Ein negativer Wert schaltet den Modus aus; UO.AllPrice() ohne Argumente wird empfohlen.
- `type` – Der zweite optionale Parameter ist TYPE/Grafik von 0 bis 65535, eine Zahl oder eine Hexadezimalzeichenfolge, zum Beispiel 0x0EED. 0 oder Abwesenheit – alle Arten. Artikelserie und Objektname sind nicht geeignet. Farbe wird nicht gefiltert.

## Rückgabewert

void: kein Wert. Aktivieren AllPrice meldet Aktivierung. Die gesendete Preiszeile zeigt an, dass die Antwort gesendet wurde, nicht die Annahme des vom Server bestätigten Preises.

## Verhalten

- Der Modus gilt für nachfolgende Übertragungen, bis er ausgeschaltet wird. Eine Preisanfrage, die bereits vor der Aufnahme/Übertragung anhängig war, wird nicht automatisch erfüllt. Reagiert nicht auf Umbenennungsanfragen von Anbietern/Geschäften.
- Erfordert, dass der Container zu einem anderen Charakter/NPC gehört, der dem Client bekannt ist. Die Berechtigung zur Verwaltung des Anbieters und die Angemessenheit des Preises werden vom Server überprüft. Der normale Rucksack, die Truhe auf dem Boden und das Land des Charakters erhalten keinen automatischen Preis.
- Bei einem Standardanbieter wird die Preisanfrage von cliloc 1043303 unabhängig von der Sprache des Kunden erkannt. Systemtextaufforderungen, die mit „Preis eingeben“, „Preis eingeben“, „Preis eingeben“, „Preis eingeben“ oder „Preis eingeben“ beginnen, werden ebenfalls unterstützt. Es wird eine unbekannte Einladung zur manuellen Beantwortung hinterlassen.
- ASCII- und Unicode-Serverabfragen werden unterstützt. Wenn die Einladung nicht innerhalb von 10 Sekunden eintrifft, wird die verzögerte Antwort abgebrochen. Bei einem Massentransfer stoppt auch die Warteschlange. Bereits gesendete Antworten werden nicht zurückgerufen.
- Der andere TYPE-Artikel erhält keinen Preis. Wenn MassMove aktiviert ist, wartet die nächste Einreichung auf die Bearbeitung der Preisanfrage; Eine unbekannte oder unangemessene Anfrage stoppt die Warteschlange, um eine Verwechslung von Elementen zu vermeiden.
- AllPrice() löscht ausstehende Preise und schaltet den Modus aus. TerminateAll(), Aufgeben, Sterben oder Kartenwechsel setzt auch den automatischen Preis zurück. Dieser Befehl ändert nicht die Preise bereits gelisteter Produkte.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Ein Preis für Folgeartikel jeglicher Art – Direktskript

**Parameter und Ablauf:**

- preis=125 – der Gesamtpreis jedes Artikels. type fehlt: alle Typen sind geeignet.
- Fügen Sie den Artikel nach dem Start manuell zum Inventar Ihres Lieferanten hinzu. Auf eine Preisanfrage antwortet der Kunde mit 125. Jeder weitere Artikel erhält bis zur Abschaltung den gleichen Preis.
- Print ähnelt nur der Aktion; Dieser Vorgang selbst überträgt nichts.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### 2. Automatischer Preis nur für einen bestimmten Typ – Skriptfunktion

**Parameter und Ablauf:**

- salePrice wird als Preis=250 übertragen. itemType wird als type=0x0F7A übertragen, nicht als serial eines separaten Produkts.
- Der Preis 250 bezieht sich auf den gesamten angezeigten Stapel. Der Befehl multipliziert den Preis nicht mit der Anzahl der darin enthaltenen Einheiten.
- Andere Typen bleiben ohne automatische Reaktion. Geben Sie für diese den Preis manuell ein oder fügen Sie AllPrice mit einem anderen Filter hinzu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

### 3. Explizit Elemente kostenlos verfügbar machen – Skriptklasse

**Parameter und Ablauf:**

- preis=0 – Senden Sie die Zeichenfolge 0 als Preis an den Server. Dadurch wird der Dialog nicht abgebrochen oder beendet.
- type=0x0F7A begrenzt den kostenlosen Preis auf diesen Typ. Das Verhalten des kostenlosen Verkaufs hängt von den Serverregeln ab.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

### 4. Automatische Preisgestaltung deaktivieren – Direktskript

**Parameter und Ablauf:**

- Keine Argumente: Der Modus ist deaktiviert und ausstehende Antworten werden gelöscht.
- Der vom Server bereits festgelegte Preis ändert sich nicht. Die nächste Preisanfrage füllt der Nutzer selbst aus.

## Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
UO.AllPrice();
```
