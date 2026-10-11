[Українська](API-UO-AutoSell) · [Русский](RU-API-UO-AutoSell) · [English](EN-API-UO-AutoSell) · [Deutsch](DE-API-UO-AutoSell) · [Français](FR-API-UO-AutoSell) · [Italiano](IT-API-UO-AutoSell) · [Español](ES-API-UO-AutoSell) · [繁體中文](ZH-TW-API-UO-AutoSell) · [日本語](JA-API-UO-AutoSell) · [한국어](KO-API-UO-AutoSell)

# UO.AutoSell

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AutoSell(object? arg0, object? arg1, object? arg2);
```

Erstellt, aktualisiert oder löscht eine automatische Verkaufsregel in der Hauptstandardliste des aktuellen Bad Newbie-Profils. Der Befehl konfiguriert die zukünftige Verarbeitung des Angebots des NPC-Verkäufers; sagt nicht „Kaufen/Verkaufen“, eröffnet kein Geschäft und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Einträge speichern](DE-Shop-Lists).

## Parameter

- `ItemType` – Grafisches Produkt 0..65535: zum Beispiel 0x0F7A – Black Pearl, 0x0F51 – Dolch. Dies ist nicht das serial des Verkäufers/Artikels und nicht das body des Charakters. Eine negative Zahl oder eine Zahl größer als 65535 wird abgelehnt. Hier ist 0xFFFF ein spezifisches graphic, keine Maske aller Güter.
- `ItemColor` – Produktfarbton: negative Zahl oder 0xFFFF – beliebig; 0 – nur unlackierte Artikel. Für präzises hue verwenden Sie 0..65534. Verwenden Sie keine Farben außerhalb dieses Bereichs: Ein positiver Wert wird in ushort umgewandelt. Erforderlich.
- `Quantity` – Die Anzahl der Wareneinheiten pro erhaltenem Ladenangebot, nicht die Anzahl der Stapel und nicht das gewünschte Guthaben im Rucksack. Das Positive ist auf 65535 begrenzt. 0/negative entfernt die Übereinstimmungsregel type+color aus der Standardeinstellung; es ist nicht „die ganze Menge“. Erforderlich.

## Rückgabewert

void – kein Wert. Rufen Sie auf einer separaten Leitung an, ohne var result = und ohne if. Das Ende des Anrufs bedeutet das Ende der Einrichtung, nicht eine erfolgreiche Transaktion. Wenn kein Profil vorhanden oder ungültig graphic ist, wird die Regel nicht erstellt; Es gibt kein numerisches Ergebnis des Fehlers. Überprüfen Sie die tatsächliche Transaktion anhand des Inhalts des Rucksacks, des Goldes und der Serverantwort.

## Verhalten

- Alle 3-Argumente sind erforderlich. Dies ist eine Regeleinstellung, keine Wartefunktion.
- Der Regelschlüssel ist graphic und die Maske hue im Standard. Der wiederholte Aufruf ersetzt die Menge und andere Felder dieser Regel; Es wird kein weiteres Limit zum vorherigen hinzugefügt. Ohne Preis/Name werden die bisherigen Einschränkungen für diese Felder aufgehoben.
- Neue/aktualisierte Regel „Enabled=true“. Der allgemeine Kauf-/Verkaufsschalter wird basierend auf dem Vorhandensein von Regeln eingestellt und das Profil wird gespeichert. Die deaktivierte Standardliste selbst ist nicht automatisch aktiviert: Sowohl der allgemeine Modus als auch die Liste müssen in den Einstellungen aktiviert sein. Andere benannte Listen werden nicht geändert.
- Die Bearbeitung beginnt mit dem Eintreffen einer Warenliste. Das Limit wird insgesamt für die Zeilen ausgegeben, die einer Regel entsprechen. Für jede Position wird die erste passende aktivierte Regel verwendet. Durch die Wiedereröffnung des Geschäfts erhalten Sie ein neues Angebot und ein neues Limit, solange die Regel aktiv ist.
- Arbeitet bei Full mit Bad Newbie; In Classic ist diese Automatisierung deaktiviert. Ersetzen Sie nicht den Namen NPC oder den Namen der gespeicherten Liste in den Parametern. [AutoBuyEx](DE-API-UO-AutoBuyEx) fügt Preis-/Namensfilter beim Kauf hinzu; [ClearShopList](DE-API-UO-ClearShopList) setzt beide Automatisierungen vollständig zurück.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erlauben Sie den Verkauf eines Dolches – direktes Drehbuch

**Parameter und Ablauf:**

- 0x0F51 – graphic Dolch, beliebig hue, 1 – einer pro Satz. Das Team wählt kein bestimmtes serial aus und testet nicht die Nützlichkeit/den Wert des Gegenstands. Wählen Sie die genaue type/Farbe Ihres Artikels aus.

```csharp
UO.AutoSell(0x0F51, -1, 1);
```

### 2. Der Verkauf nur einer Robe einer bestimmten Farbe ist eine Funktion des Drehbuchs

**Parameter und Ablauf:**

- 0x1F03 ist ein Beispiel für eine Standardrobe graphic, 0x0044 ist ein Beispiel für hue. Ersetzen Sie beides durch Ihr Produkt. 5 – Einheiten, nicht Preis; Die Mindestpreis- und Namensparameter Sell/AutoSell werden nicht akzeptiert. Der Server muss den Artikel in das Verkaufsangebot aufnehmen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoSell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3. Deaktivieren Sie zwei Arten von Verkäufen, bevor Sie zu NPC gehen – Skriptklasse

**Parameter und Ablauf:**

- Der Prozedurname ist willkürlich; itemType und hue sind seine Parameter. Andere Regeln, Einkäufe und benutzerdefinierte benannte Listen bleiben erhalten. Wenn eine andere aktivierte Liste diese Artikel ebenfalls verkauft, deaktivieren Sie die entsprechende Regel darin über die Einstellungen.

## Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.AutoSell(itemType, hue, 0);
    }
}
```
