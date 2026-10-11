[Українська](API-UO-ClientTargetResponsePresent) · [Русский](RU-API-UO-ClientTargetResponsePresent) · [English](EN-API-UO-ClientTargetResponsePresent) · [Deutsch](DE-API-UO-ClientTargetResponsePresent) · [Français](FR-API-UO-ClientTargetResponsePresent) · [Italiano](IT-API-UO-ClientTargetResponsePresent) · [Español](ES-API-UO-ClientTargetResponsePresent) · [繁體中文](ZH-TW-API-UO-ClientTargetResponsePresent) · [日本語](JA-API-UO-ClientTargetResponsePresent) · [한국어](KO-API-UO-ClientTargetResponsePresent)

# UO.ClientTargetResponsePresent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int 1 – Rückruf hat bereits geantwortet, einschließlich Stornierung; 0 – die neue Auswahl ist noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch gibt ClientTargetResponse ein leeres Array zurück.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Zeigt nicht das Vorhandensein einer Serversicht an und beschreibt nicht die WaitTarget-Warteschlange.
- Das Lesen des Ergebnisses setzt dieses Flag nicht zurück; es wird beim nächsten ClientRequest* zurückgesetzt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Abbrechen ist eine Antwort, aber kein Objekt – ein reines Skript

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Überprüfen Sie die Bereitschaft nach der Auswahl eines Objekts – Skriptfunktion

**Parameter und Ablauf:**

- Sowohl die Bereitschaft der Antwort als auch ihr Inhalt werden überprüft. Das Attribut 1 ist nicht das serial-Objekt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

### 3. Umfrage zur Zellauswahlbereitschaft – Skriptklasse

**Parameter und Ablauf:**

- Die Abfrage ist auf fünf Sekunden begrenzt. Erfolgt keine Antwort, wird der Cursor abgebrochen; X/Y/Z-Felder werden nur aus der vollständigen Antwort gelesen.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```
