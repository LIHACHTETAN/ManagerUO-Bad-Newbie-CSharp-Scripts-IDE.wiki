[Українська](API-UO-AutoBuy) · [Русский](RU-API-UO-AutoBuy) · [English](EN-API-UO-AutoBuy) · [Deutsch](DE-API-UO-AutoBuy) · [Français](FR-API-UO-AutoBuy) · [Italiano](IT-API-UO-AutoBuy) · [Español](ES-API-UO-AutoBuy) · [繁體中文](ZH-TW-API-UO-AutoBuy) · [日本語](JA-API-UO-AutoBuy) · [한국어](KO-API-UO-AutoBuy)

# UO.AutoBuy

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AutoBuy(object? arg0, object? arg1, object? arg2);
```

Erstellt, aktualisiert oder löscht eine automatische Kaufregel in der Hauptstandardliste des aktuellen Bad Newbie-Profils. Der Befehl konfiguriert die zukünftige Verarbeitung des Angebots des NPC-Verkäufers; sagt nicht „Kaufen/Verkaufen“, eröffnet kein Geschäft und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Einträge speichern](DE-Shop-Lists).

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

### 1. Bereiten Sie den Kauf einer Reagenzieneinheit vor – direktes Skript

**Parameter und Ablauf:**

- 0x0F7A – graphic Reagenz, nicht ID NPC. Menge – 1; Farbe - beliebig. In diesem Formular ist keine Preisobergrenze angegeben. Das Skript selbst sagt nichts und öffnet den Store nicht. Die Regel gilt weiterhin für nachfolgende Sätze, bis Sie sie ändern/deaktivieren.

```csharp
UO.AutoBuy(0x0F7A, -1, 1);
```

### 2. Richten Sie einen Reagenzienvorrat für ein Filialangebot ein – Skriptfunktion

**Parameter und Ablauf:**

- 20 - in maximal einer Antwort des Ladens und nicht „Bring die Menge mit“. 20». U AutoBuy Es gibt keine Preis- und Namensargumente. Wenn Sie sie brauchen, verwenden Sie AutoBuyEx; Das vollständige Beispiel finden Sie unter dem folgenden Link. Mangel an Waren, Geld und Serverregeln bestimmen den Ausgang.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0F7A, 0, 20);
    return null;
}
```

### 3. Ausgewählte Regeln entfernen, ohne andere Listen zurückzusetzen – Skriptklasse

**Parameter und Ablauf:**

- Der Assistent akzeptiert graphic. Nur Standardregeln mit AnyHue werden gelöscht; die einzelnen Regeln hue=0 bleiben erhalten. Dadurch wird ein bereits an den Server gesendeter Deal nicht storniert. Um eine exakte Farbe zu entfernen, übergeben Sie dasselbe hue, mit dem die Regel erstellt wurde.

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
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuy(itemType, -1, 0);
    }
}
```
