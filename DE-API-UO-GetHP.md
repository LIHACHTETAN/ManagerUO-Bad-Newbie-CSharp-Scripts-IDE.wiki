[Українська](API-UO-GetHP) · [Русский](RU-API-UO-GetHP) · [English](EN-API-UO-GetHP) · [Deutsch](DE-API-UO-GetHP) · [Français](FR-API-UO-GetHP) · [Italiano](IT-API-UO-GetHP) · [Español](ES-API-UO-GetHP) · [繁體中文](ZH-TW-API-UO-GetHP) · [日本語](JA-API-UO-GetHP) · [한국어](KO-API-UO-GetHP)

# UO.GetHP

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetHP();
int UO.GetHP(object? arg0);
```

Liest den aktuellen Zustand aus dem lokalen Modell.

## Parameter

- `ObjID` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.
- `id` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

## Rückgabewert

int ist der Wert des Feldes Treffer, nicht der Prozentsatz und nicht bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

## Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

## Beispiel .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion ReadValue – Skriptklasse

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt; Exists prüft die Existenz. obj ist der einzige Parameter von ReadValue. Die Funktion gibt die Befehlsnummer unverändert zurück und wird vollständig angegeben.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
