[Українська](API-UO-IsNpc) · [Русский](RU-API-UO-IsNpc) · [English](EN-API-UO-IsNpc) · [Deutsch](DE-API-UO-IsNpc) · [Français](FR-API-UO-IsNpc) · [Italiano](IT-API-UO-IsNpc) · [Español](ES-API-UO-IsNpc) · [繁體中文](ZH-TW-API-UO-IsNpc) · [日本語](JA-API-UO-IsNpc) · [한국어](KO-API-UO-IsNpc)

# UO.IsNpc

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.IsNpc();
int UO.IsNpc(object? arg0);
```

## Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, Laststatus, Finditem, Lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Nur bei IsNpc ist auch eine Form ohne Argumente registriert: self wird verwendet.
- `ObjID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, Laststatus, Finditem, Lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Nur bei IsNpc ist auch eine Form ohne Argumente registriert: self wird verwendet.

## Rückgabewert

int 1 - geladen, nicht gelöscht mobile. int 0 – ein unbekanntes Objekt serial oder ein entferntes Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: Auch der eigene Charakter und andere Spieler geben 1.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Der Spielmanager behandelt IsNpc und IsNPC als gleichnamige Varianten; Verwenden Sie im C#-Quellcode die genaue Schreibweise der öffentlichen Form. Dieses Ergebnis kann den Spieler nicht zuverlässig von NPC unterscheiden; Die Regeln für diese Unterscheidung hängen vom Server ab.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Testen Sie Ihren eigenen Charakter – direktes Drehbuch

**Parameter und Ablauf:**

- Die Form ohne Argumente wählt self aus. Das Ergebnis 1/0 ist nicht serial und unterscheidet NPC nicht vom Spieler.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

### 2. Die Unterscheidung zwischen mobile, Objekt und unbekanntem Ziel ist eine Funktion des Skripts

**Parameter und Ablauf:**

- lasttarget vorwählen. Zunächst wird die Beladung des Objekts überprüft; Die mobile-Klassifizierung definiert nicht seine Feindseligkeit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

### 3. Lesetreffer, die dem Client nur aus der Skriptklasse mobile bekannt sind

**Parameter und Ablauf:**

- Die Treffer anderer Personen können vom Server normalisiert werden. Bei der Prüfung wird nicht nach dem vollständigen Status gefragt.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```
