[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Berechnet die Richtung von einem Weltpunkt zum anderen. Der Charakter bewegt sich nicht.

## Parameter

- `Xfrom` — X-Koordinate des Startpunkts.
- `Yfrom` — Y-Koordinate des Startpunkts.
- `Xto` – X-Koordinate des Ziels.
- `Yto` – Y-Koordinate des Ziels.

## Rückgabewert

int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.

## Verhalten

- Nur Koordinaten berechnen: keine Stapel, kein Warten, kein Laden der Karte, keine Hindernisprüfung, kein Z, keine Weltkarte. Das Team sucht nicht nach einer passierbaren Route und übernimmt keine Garantie für das Erreichen des Ziels. Die Punkte müssen zum selben Koordinatensystem gehören; Das Vermeiden von Hindernissen kann den Weg verlängern.
- Alle vier Parameter werden benötigt. Senden Sie Weltkoordinaten int im dokumentierten Bereich 0..65535. object? in der Signatur weist auf einen Universaladapter hin, nicht auf den ID des Artikels. Diese Befehle haben keine Standardwerte, keine Koordinaten innerhalb der Truhe, kein fünftes Z und keine Überladung mit einem Objekt.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkte Berechnung – direktes Skript

**Parameter und Ablauf:**

- Ursprung (100,100), Ziel (101,100): X erhöht sich, Y ändert sich nicht. Hauptrückführung int 2 – Osten. Der Bewegungsbefehl wird nicht aufgerufen.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2. Die korrekte Überprüfung des Ergebnisses ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Beide Punkte sind gleich (100,100). Direction=100 bedeutet eine Übereinstimmung, daher gibt Main string „already there“ zurück. An verschiedenen Stellen funktioniert eine andere Verzweigung. Es wird 100 überprüft, nicht true.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Skriptanalyse – Skriptklasse

**Parameter und Ablauf:**

- Beim Übergang von (20,20) zu (19,21) nimmt X ab und Y zu: UO.CalcDir gibt 5 zurück. RebuildDirection zeigt alle Zweige dieses Algorithmus und gibt auch 5 aus. Main gibt „5:5“ zurück. Alle vier Assistentenparameter haben die gleiche Koordinatenbedeutung.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
