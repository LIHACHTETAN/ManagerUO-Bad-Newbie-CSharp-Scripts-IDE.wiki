[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetShopList();
```

Liest die Produkte des letzten aktiven Angebots des NPC-Verkäufers. Ermöglicht die Überprüfung von Art, Menge und Preis vor dem Kauf oder Verkauf.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array von string – Array von Strings, Indizes von 0. Jede Zeile: serial|graphic|hue|Betrag|Preis|Name. Seriell – ID spezifische Position, graphic – Typ, hue – Farbe; Die ersten drei Felder werden im 0x-Format geschrieben. Menge – verfügbare Einheiten abzüglich des Entwurfs im Fenster, Preis – Preis einer Einheit, Name – Name. Dies ist keine serial-Liste und keine bool-Liste. Wenn kein Angebot vorliegt, ist das Array leer. Der Name kann | enthalten: Die ersten fünf Trennzeichen definieren die Felder, der Rest ist der Name.

## Verhalten

- Öffnen Sie zunächst als normale Spielaktion einen Kauf oder Verkauf am gewünschten NPC und warten Sie, bis der Server ein Angebot macht. Diese Teams selbst suchen nicht nach einem Verkäufer, eröffnen keinen Handel, legen keinen Preis für einen persönlichen Verkäufer fest und übertragen keine Gegenstände zwischen Truhen. ID des Verkäufers wird nicht als Parameter übergeben: Bei mehreren Angeboten wird das letzte verwendet.
- Im Manager wird das Angebot in der Spielsitzung gespeichert. Beim Schließen des grafischen Clients werden der Vorschlag und der Entwurf gespeichert, beim Öffnen wird das Fenster wiederhergestellt. Durch Schließen des Stores selbst, Antworten, Schließen des Servers oder Trennen der Verbindung wird das Angebot entfernt. Autobuy/Autosell Bad Newbie kann es vor dem Skript verarbeiten.
- Beim Lesen werden keine Anfragen an den Server gesendet. Dies ist eine Momentaufnahme der bereits erhaltenen Lieferung, keine Garantie für den aktuellen Bestand an NPC. Das Mengenfeld spiegelt die Einheiten wider, nicht die Anzahl der Reihen/Stapel. ArrayLength(Zeilen) zählt Positionen. Preise hier lesen Sie GetShopList; SendShopReply akzeptiert den Preis nicht.
- Die explizite Liste ersetzt den Entwurf und wird ihm nicht hinzugefügt. Durch Wiederholen eines serial wird die Menge addiert; Die Gesamtsumme ist durch die Gesamtmenge des Artikels im Angebot begrenzt. Unbekannt serial, falsche oder nicht positive Menge lehnt die gesamte Antwort vor dem Absenden ab und speichert das Angebot. Wenn kein Satz vorhanden ist, meldet SendShopReply einen Fehler. Die Zeile „0“ ist kein Rückgängig-Befehl; verwenden "".

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erste Position analysieren – direktes Skript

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

### 2. Kaufen Sie bis zu zehn Bandagen zum limitierten Preis – Script-Funktion

**Parameter und Ablauf:**

- Nur für das KAUF-Angebot vor der Eröffnung. 0x0E21 – Bandagen, 5 – maximaler Stückpreis, 10 – erforderliche Menge. Die erste geeignete Position wird eingenommen; genaues serial wird aus dem Satz gelesen. Der Code löst nicht den eigentlichen Kauf aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Berechnen Sie den verfügbaren Bestand des ausgewählten Typs – Szenarioklasse

**Parameter und Ablauf:**

- Die Hilfsfunktion ist vollständig angegeben: Sie summiert das Betragsfeld aller Positionen des angegebenen Typs. Wenn die Klausel leer ist, wird 0 zurückgegeben; Dies ist die Anzahl der verfügbaren Einheiten, nicht die Anzahl der Tiere oder Gegenstände des Charakters.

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
