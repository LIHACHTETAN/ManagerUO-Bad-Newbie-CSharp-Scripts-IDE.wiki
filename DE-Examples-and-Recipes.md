[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# Beispiele für C#-Skripte

Alle Beispiele werden als `.csx` gespeichert. Sie verwenden Spieldaten aus der aktuellen Sitzung.

## Lokale Nachricht

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## Mehrere Koordinatenkontrollen

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## Sammlungen und Berechnungen

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## Argumente starten

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

Syntax, Async, UO-Aufrufe und Argumentsplitting werden durch die automatische C#-Probe überprüft. Die tatsächliche Serverantwort wird separat überprüft.
