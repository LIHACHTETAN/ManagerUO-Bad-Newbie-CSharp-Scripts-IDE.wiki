[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

Fordert das Mounten des ausgewählten Mounts/Elements an.

## Parameter

- `mount` – Optionale serial-Ziele. Ohne Argument wird LastTarget genommen. Das ist ID, nicht graphic/type. Ein stromführender mobile muss geladen sein und darf nicht weiter als eine Zelle entfernt sein; Der Gegenstand muss sich im Inventar des Charakters befinden (z. B. ein ätherisches Reittier). Ein beliebiger Gegenstand im Inventar wird nicht montierbar: Der Server entscheidet.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie als separate Leitung auf, vergleichen Sie das Ergebnis nicht mit 1/true. Überprüfen Sie die 25-Ebene, nachdem der Server antwortet.

## Verhalten

- Der Befehl sendet eine Anfrage zur Verwendung des Protokollobjekts UO (0x06) ohne Mausemulation. Es umgeht den üblichen double-Klick-Handler der Schnittstelle: Im Kriegsmodus wird die Anfrage nicht durch einen Angriff ersetzt.
- Der Zustand der Halterung wird aus dem Layer 25 gelesen. Es ändert sich nach den Serverdaten; Die Rückkehr vom Kommando bestätigt nicht den Abschluss der Landung/des Absteigens.
- Wiederholte Mount-/Dismount-Anfragen werden vorübergehend zusammengeführt: Es wird keine neue Anfrage gesendet, bis ein Layer-Wechsel, ein Zeichenwechsel oder 5 Sekunden vergangen sind. Dies schützt vor Duplikaten zwischen Skripten.
- Wenn der Charakter abwesend, nicht im Spiel oder wegen eines toten Charakters ist, wird die Anfrage nicht gesendet. Die endgültigen Regeln für Eigentum, Verfügbarkeit und Sitzplätze werden vom Server festgelegt.
- Wenn der Charakter bereits gemountet ist, das Ziel 0/self ist, zerstört, tot oder aufgrund der angegebenen Bedingungen nicht verfügbar ist, wird die Anfrage nicht gesendet. Der am Boden liegende Gegenstand wird abgewiesen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Ohne Parameter auf lasttarget landen – direktes Skript

**Parameter und Ablauf:**

- Keine Argumente: LastTarget wird verwendet. Print bestätigt nicht die Zustimmung des Servers.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Übergeben Sie explizites ID und überprüfen Sie die Layer-Skriptfunktion

**Parameter und Ablauf:**

- mount=target, Zahl 25 bezieht sich auf die benutzerdefinierte Zeichenebene. Wenn Sie bereits mitfahren, ist eine erneute Anfrage nicht erforderlich.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Funktion mit begrenztem Warten – Skriptklasse

**Parameter und Ablauf:**

- Ziel – ID Ziele. Eine Anfrage, dann wartet bis 20 50 ms. true/false gibt unseren Helfer zurück, UO.Mount selbst gibt Unit zurück.
- false bedeutet, dass die Ebene nicht innerhalb dieses Zeitraums angezeigt wurde; Eine verspätete Serverantwort ist weiterhin möglich.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
