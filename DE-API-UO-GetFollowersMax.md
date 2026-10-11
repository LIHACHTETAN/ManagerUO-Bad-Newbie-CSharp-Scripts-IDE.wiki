[Українська](API-UO-GetFollowersMax) · [Русский](RU-API-UO-GetFollowersMax) · [English](EN-API-UO-GetFollowersMax) · [Deutsch](DE-API-UO-GetFollowersMax) · [Français](FR-API-UO-GetFollowersMax) · [Italiano](IT-API-UO-GetFollowersMax) · [Español](ES-API-UO-GetFollowersMax) · [繁體中文](ZH-TW-API-UO-GetFollowersMax) · [日本語](JA-API-UO-GetFollowersMax) · [한국어](KO-API-UO-GetFollowersMax)

# UO.GetFollowersMax

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetFollowersMax();
```

Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat. Followers zeigt die belegten Kontrollplätze, FollowersMax ist deren Gesamtlimit. Hierbei handelt es sich nicht um die Anzahl der Tiere in der Nähe oder um den Bewegungsbefehl Follow.
Liest den Statuszähler deines Charakters: maximale Anzahl an Haustierkontrollslots.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int – maximale Haustierkontrollslots, 0..255 im Client-Modell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

## Verhalten

- Beispielsweise ist 3 von 5 belegt – Steckplatz 2 ist frei. Der Wert 4 kann vier Kreaturen für einen Slot, eine für vier oder eine andere Kombination bedeuten. Für eine Kreatur bei 2 reicht der Check-Slot „Beschäftigt < Maximum“ nicht aus: Sie benötigen Maximum – Aktuell >= 2. Die Kosten einer bestimmten Kreatur und das Limit werden vom Server bestimmt; Ersetzen Sie FollowersMax nicht durch die Konstante 5.
- 0 beweist nicht, dass das Haustier verloren gegangen ist, gestorben ist oder freigelassen wurde: Es kann leer sein oder der Status wurde noch nicht aktualisiert. Ein Anstieg des Zählers ist nur ein zusätzliches Zeichen für einen Kontrollwechsel; Es bestimmt nicht, welche Kreatur gezähmt wird. Überprüfen Sie auch die Nachrichten vom Server und vom Haustier selbst. Diese Plätze sind nicht gleichbedeutend mit Plätzen im Stall.
- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.FollowersMax, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PetsMax/FollowersMax meldet das gesamte Slot-Limit, das der Server ab dem Status type >= 3 zulässt, nicht freie Slots. Möglicherweise sind mehr Slots als das Limit belegt. Betrachten Sie die freie Kapazität als Maximum – Strom, und ersetzen Sie das negative Ergebnis durch 0. Das Team gibt nichts frei, zähmt nichts und ruft nichts auf.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Berechnen Sie die verfügbaren Slots vor dem Beenden – direktes Skript

**Parameter und Ablauf:**

- Strom – Besetzt, Maximum – Grenze, freeSlots – Differenz. Bei einem unbekannten/Null-Limit oder inkonsistenten Daten wird das Beispiel beendet, ohne zu bestätigen, dass der Speicherplatz frei ist. Der Befehl liest nur den neuesten Status, fordert kein neues Update an.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Überprüfen Sie die Kapazität vor der Tierzähmung – Skriptfunktion

**Parameter und Ablauf:**

- Wählen Sie zunächst das gewünschte Tier aus, sodass dessen ID in lasttarget liegt. requiredSlots=2 – Beispieleinstellung, ersetzen Sie sie durch die tatsächlichen Kosten dieser Kreatur auf Ihrem Server. Wenn nicht genügend Platz vorhanden ist, wird das Ziel nicht festgelegt und die Fertigkeit nicht aufgerufen. Andernfalls wird die Warteschlange des Ziels VOR dem einzelnen Argument UseSkill(„Animal Taming“) vorbereitet. Das Starten eines Versuchs garantiert keinen Erfolg: Geschicklichkeit, Reichweite, Zähmbarkeit und Serverreaktion sind wichtig.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Wiederverwendungsprüfung für Kreaturen mit unterschiedlichen Kosten – Szenarioklasse

**Parameter und Ablauf:**

- CanAddFollower ist ein vollständig deklarierter Benutzerhelfer, kein neuer UO-Befehl. Es gibt 1/true zurück, wenn ein ausreichendes Cache-Limit vorhanden ist, andernfalls 0/false. Der extraSlots-Parameter sind die Kosten der Kreatur, die HINZUGEFÜGT wird, nicht ihr type/ID. 2 – Beispiel; Die Funktion zähmt oder beschwört nicht. Die Prüfung sollte unmittelbar vor der Maßnahme wiederholt werden.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
