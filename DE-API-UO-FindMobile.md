[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Findet mithilfe gemeinsamer Zeichenfolgenfilter den nächstgelegenen geladenen Charakter bzw. die geladene Kreatur. Der Spieler selbst ist ausgeschlossen.

## Parameter

- `stateFilter` – Normalerweise alle / lebendig / tot; optional. Alle Argumente in der Implementierung sind Filterzeichenfolgen, daher ist es akzeptabel, mehrere Wörter in einem Argument zu kombinieren.
- `rangeFilter` – Typischerweise alle / nah (0..4) / mittel (5..9) / fern (von 10 bis Gesamtradius). Numerischer Radius wird an dieser Position nicht akzeptiert; die Gesamtgrenze ändert sich durch UO.FindDistance(value).
- `verticalFilter` - alles / oben / unten. oben: Kandidat.Z > self.Z, unten: Kandidat.Z < self.Z. Hierbei handelt es sich nicht um eine Boden- oder Z-Zahlentoleranz.
- `directionOrKind` – Die vierte Position des Formulars mit vier Argumenten: alle, Norden/Süden/Osten/Westen oder Mensch/NPC/Mob. Kann eine zusammengesetzte Zeichenfolge sein.
- `directionFilter` – Die vierte Position des Formulars mit fünf Argumenten: alle oder der Vergleich X/Y Nord/Süd/Ost/West. Dies ist die Position relativ zu self, nicht die Blickrichtung.
- `kindFilter` – Fünfte Position: alle / Mensch / NPC / Mob. Der Mensch umfasst männliche und weibliche Körper: 0x0190 – männlicher Mensch, 0x0191 – weiblicher Mensch, sowie die Standardkörper von Elfen/Wasserspeiern und Geistern. Vollständige Liste: Mensch. NPC – IsNpc und Mensch; Mob – IsNpc und NICHT menschlich. Die Wörter Monster und weiblich werden nicht akzeptiert.

## Rückgabewert

int: serial von einem mobile oder 0, wenn es keine Übereinstimmungen gibt. Es ist keine Menge, kein Array, nicht type und nicht bool. Scheck gefunden != 0 bedeutet das Vorhandensein des Ergebnisses; Vergleich gefunden == true ist in C# nicht gültig: int ist nicht mit bool vergleichbar.

## Verhalten

- Gilt für UO.FindMobile: 0 bis 5 Argumente. Die fehlenden Endargumente sind alle. Jedes Argument kann ein oder mehrere Wörter enthalten, getrennt durch Leerzeichen, Tabulator, Komma, Semikolon, | oder +. Alle Bedingungen werden durch AND zusammengefasst; Symbol | bedeutet hier nicht OR.
- Die Suche berücksichtigt nur heruntergeladene Mobiltelefone, schließt self aus und begrenzt die Entfernung auf max(1, UO.FindDistance()). Der Abstand wird nach der Regel max(abs(dx), abs(dy)); gemessen. ein diagonales Quadrat zählt als eins. Bei sich bewegenden Objekten kann die Entfernung die Schrittreihe berücksichtigen und die X/Y/Z-Vergleiche lesen die aktuellen Koordinaten aus.
- Unter den Passenden wird derjenige ausgewählt, der am nächsten kommt; bei gleichem Abstand - kleiner serial. Gibt int serial oder 0 anstelle von true/false, Anzahl oder Array zurück.
- UO.FindMobile ändert nicht FindItem/FindCount/GetFoundItems, wendet Ignore und UO.FindVertical nicht an und überprüft nicht die Sicht, Passierbarkeit oder Sichtlinie. Es werden keine entfernten Objekte verschoben, angezielt oder geladen.
- Numerische Radien/Z/Richtungen, Wörter Monster, Nordosten, Nordwesten, Südosten, Südwesten sind keine Filter. Ein unbekanntes Wort verursacht einen Fehler bei der Prüfung eines Kandidaten; Wenn es keine Kandidaten gibt, kann dieser Abschnitt nicht ausgeführt werden. Kombinieren Sie für einen diagonalen Bereich Nordosten usw.; Verwenden Sie zur numerischen Überprüfung die Eigenschaften gefundener Objekte oder UO.GetMobiles().

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Suchen und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- Alles, alles, oben bestanden: Die Höhe des Objekts ist unbedingt größer als das Z des Zeichens. Gleiches Z ist nicht geeignet.
- 0 wird verarbeitet, bevor Eigenschaften gelesen werden. Print zeigt ID, Namen und Höhen; Es wird keine Spielaktion ausgelöst.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Kombination von Bedingungen mit Zeitradius – Skriptfunktion

**Parameter und Ablauf:**

- 18 – externer Grenzwert; lebendig, nah, alle, alle, Mob legt kooperative Bedingungen fest. nah bleibt der Bereich bis 4, mittel - 5..9, fern - von 10.
- Gibt bei normalem Abschluss oder einem behandelten Fehler schließlich den vorherigen Radius zurück. Das Skript erweitert das Laden der Welt nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Funktion für zusammengesetzten Filter – Skriptklasse

**Parameter und Ablauf:**

- Die Zeichenfolge „Nordosten“ wird an den Helfer übergeben. Dabei handelt es sich um mehrere Bedingungen einer Anfrage und nicht um eine sequentielle Suche nach unterschiedlichen Zielen.
- FindAndDescribe wird vollständig deklariert. Es gibt ID/0 zurück, ohne das Ziel oder den Charakter zu ändern.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Finden Sie die Kreatur und überprüfen Sie separat die genaue Entfernung – direktes Skript

**Parameter und Ablauf:**

- alive/all/all/all/mob – fünf unterstützte Positionen. Der Abstand 2 wird überprüft, nachdem das nächstgelegene Ergebnis erhalten wurde.
- Ein solches Skript überprüft nicht den Weg zur Kreatur und setzt sich nicht in Bewegung.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
